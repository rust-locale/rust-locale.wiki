# Locale

We propose at least two built-in abstract operations for constructing `Locales`:

1. `BuildStrictLocale` will accept a language tag as input and will produce a structurally valid, canonicalized `Locale` or an error.

 * Structural validity is determined by [`IsStructurallyValidLanguageTag`](http://www.ecma-international.org/ecma-402/2.0/#sec-isstructurallyvalidlanguagetag).
 * Canonicalization is performed as [`CanonicalizeLanguageTag`](http://www.ecma-international.org/ecma-402/2.0/#sec-canonicalizelanguagetag).

 We'll call such a `Locale` "strict".

2. `BuildLenientLocale` will accept a language tag as input and will produce a `Locale` object. Structural validity and canonicalization will not be performed. Since checks are not performed, the "tag" may or may not conform to BCP 47.

 We'll call such a `Locale` "lenient". Examples of lenient `Locales` might be the `"C"` or `"POSIX"` locales or a fake `"qa-QA"` `Locale` used for testing and quality assurance purposes.

## `Locale` objects

`Locale` objects will consist of at least these logical fields:

+ `tag`: the complete language tag provided as input to the abstract constructors
+ `language`
 * strict `Locales`: the language part of the tag
 * lenient `Locales`: n/a (`None`?, `Err`? `()`?)
+ `script`
+ `region`
+ `variant`
+ `extensions`

`script`, `region`, `variant`, `extension` fields follow the same pattern established in the `language` field for strict and lenient `Locales`.