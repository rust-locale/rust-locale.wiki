# Locale

`Locale` describes the user's settings and preferences for locale-aware operations. It is represented with a string tag with syntax derived from [RFC5646].

## Syntax

    locale = tag *( ":" [ category "=" ] tag )
    tag = langtag
        / irregular
    category = 1*ALPHANUM
    langtag = language
            [ SEP script ]
            [ SEP region ]
            *( SEP variant )
            *( SEP extension )
    language = 2*3ALPHA [ SEP 3ALPHA ]
    script = 4ALPHA
    region = 2ALPHA
           / 3DIGIT
    variant = 5*8ALPHANUM
            / DIGIT 3ALPHANUM
    extension = ALPHANUM 1*( SEP 2*8ALPHANUM )
    irregular = ALPHANUM SEP *( SEP / ALPHANUM )

The `langtag` production follows the [RFC5646] grammar except the 4–8-letter language and more than one sublanguages are (for the moment) omitted as they don't seem to be ever useful in practice.

The alternate tags after `:` act as fallbacks if no data is available for the primary language.

The alternate tags marked with _category_ are category-specific overrides. If a category-specific override is specified, only that tag, plus generic tags that _follow_ it, are used for that category.

## Unix locale interpretation

### Locale tag conversion

The Unix format is

    unix_locale = langtag
                [ SEP region ]
                [ "@" unix_variant ]
                [ "." encoding ]
    unix_variant = 1*ALPHANUM
    encoding = 1*( SEP \ ALPHANUM )

The `langtag` does not support sublanguage in Unix, but reusing the production does not seem to be problem.

The `unix_variant` unfortunately has different interpretation for different values, so it is checked against values seen in the wild and converted:

 - `latin`, `Latn`, `cyrillic`, `hebrew` and other script names are converted to corresponding 4-letter script subtag.
 - Variants that have corresponding definition in [language subtag registry](http://www.iana.org/assignments/language-subtag-registry/language-subtag-registry) are converted to those variants.
 - Anything else is converted to [Unicode `u-va-`-extension](http://www.unicode.org/reports/tr35/#UnicodeVariantIdentifier).

The special values "C" and "POSIX" are interpreted as the root locale, represented by empty string (or "und"??).

### Overall configuration

The Unix configuration is interpreted to match the libc interpretation:

- If the `LC_ALL` variable is defined, its content is converted and processing ends.
- Otherwise:
    - The `LANG` variable is used as primary locale.
    - If `LANG` is not defined, but `LANGUAGE` is, the first part until `:` is used as primary locale.
    - Content of any `LC_`* variable that is defined and different from the primary locale is added category-specific override.
    - Any remaining tags from `LANGUAGE` that are different from the primary locale are added as alternates.

## Windows locale interpretation

Windows has system, user and UI defaults, plus some configurable overrides.

Looking at the "Region And Language" dialog in "Control Panel":

 - The UI language appears to be intended as `messages=` category override.
 - Date and time formats can be selected.
 - All numeric and monetary items, plus date and time formats, can be overridden with custom values.

The values will be read using the native API and interpreted as:

 - The user default language is the primary tag.
 - The UI language is the `messages` override.
 - The system default language is the fallback.
 - The overriden items will be represented with [Unicode `u-` extensions](http://www.unicode.org/reports/tr35/#Key_And_Type_Definitions_) where they exist and our own `x-` extensions using the same general format for the rest (`gs` with char code for group separator, `ds` with car code for decimal separator etc.).

Detecting whether the setting is overridden might be somewhat tricky; I have not checked yet.

## `Locale` objects

`Locale` objects will have following accessors:

- `tag() -> LanguageTag`: the primary tag.
- `tags() -> LanguageTagIterator`: iterator over tags including the alternates.
- `category(&str) -> TagIterator`: iterator over tags for that category.

The `LanguageTag` sub-object will further have accessors for:

+ `language`
+ `script`
+ `region`
+ `variants`: iterator, probably
+ `extensions`:
  + iterator, probably. Also, the values are combined in the tag, but the iterator should return them separately,  e.g. for `…-u-fw-mon-hc-h24-ms-metric` it should return `u-fw-mon`, `u-hc-h24` and `u-ms-metric`.
  + getter: with extensions like `…-u-fw-mon-hc-h24-ms-metric`, `get_extension("fw") returns "mon"`, etc.

The `TagIterator` object will be `Into<Locale>` (which will join all the tags with `:`).

## Actualizing locales

There will have to be an operation, that will take a `Locale` and return something selected from what we actually have data for, matched according to [RFC4647], against the set for which we actually have data. The returned object will have to provide:

* The fully expanded tag (always with script, but possibly without region if it is invariant locale).
* Native name for the language and locale.
* English name for the language and locale.

## Enumerating locales

There will also have to be an operation to enumerate locales for which we have:

* messages
* any data (numeric, monetary, date&time etc.).

This will return the information object like the previous point.

[RFC5646]: https://www.rfc-editor.org/rfc/rfc5646.txt
[RFC4647]: https://www.rfc-editor.org/rfc/rfc4647.txt