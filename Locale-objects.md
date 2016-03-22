# Locale objects

There are a few of ways of thinking about locales. One is the `C++` way, another would be the `Java` way. There are others, of course.

In our prior discussions, we have largely talked about locales as if we're using `C++`. We brought along some of the terminology and the structure of the locales themselves (reference-counted facets, for example).

The `Java` internationalization API is used like so:

+ create (or get) a `Locale` instance (`Locale loc = new Locale("de-DE");`)
+ create an instance of a locale-sensitive class, like a `NumberFormat`, `DateFormat`, or `ShoeSizeFormat`, etc.
+ use the operation for your locale-sensitive purposes: `System.out.println(NumberFormat.getInstance(loc).format(5))`

In this way, the `Locale` is simple. It is merely an identifier for a culture, geographical or political region, or language.

In `C++`'s localization API, something like the above would be:

+ create a `std::locale` instance (`locale loc("de_DE");`)
+ get a reference to a `Facet` from the locale instance like so `use_facet<ctype<wchar_t>>(loc)` (or using another explicit template spec to indicate which `Facet`)
+ use the `Facet`'s methods to satisfy your locale-sensitive needs.

If we follow the `C++` style, we provide access to locale-sensitive services directly through `Locale` instances. Custom services can be provided by inheriting from a `Facet` trait.

If we follow the `Java` style, `Locale` instances are used to construct instances of locale-sensitive service types. Custom services would be implemented however they need to be. Constructors or Builder-classes would merely accept a `Locale` instance in order to configure their locale-sensitive operations.

---

# `C++` vs `Java`

The `C++` style appears to be more complicated, requiring coupling between `locale`s and `Facet`s. A user needs to register custom (or different) `Facet`s with a locale, and then they have to retrieve a reference to it from the locale itself. The locale also apparently needs to track the references it has handed out.

By comparison, the `Java` style decouples the `Locale` instances from the services which use them, obviating the need to register custom services with locales or to reference-count services or any other such nonsense.

---

# Relevant standards

`Locale`s should be constructed using language tags like those specified in [BCP-47](https://www.rfc-editor.org/bcp/bcp47.txt) along with BCP-47 extensions described in UTS #35 ([Unicode Locale Data Markup Language](http://www.unicode.org/reports/tr35/#Unicode_Language_and_Locale_Identifiers)).

# Logical fields

`Locale` instances will provide access to these fields:

+ language
+ script
+ region
+ variant
+ extensions

Our `Locale` implementation may canonicalize language tags. It should check well-formedness of the language tags, but doesn't necessarily need to check validity of language tags.

## POSIX locales?

Our `Locales` _should not_ specify encoding. Encoding is not the concern of a locale. Locale-sensitive operations can be conducted independent of encoding. IO streams and buffers are the layers of a system which are more correctly concerned with encoding.