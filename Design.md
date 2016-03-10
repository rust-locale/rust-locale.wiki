Note: All names are open to bikeshedding.

# Base interface

## The `Locale` struct

This holds all information about specific locale. Mostly it is just a container.

    struct Locale {
        // some fields omitted
    }

### Methods

* Generic interface for returning “facets”:

    Getter

        fn facet<F: Facet>(&self) -> &F;

    and reference getter:

        fn ref_facet<F: Facet>(&self) -> Arc<F>;

    The later is needed so we can create facet that depends on other facets that already exist in the default or other `Locale`.

    TODO: Setting could be done with a method that consumes the old instance and produces a new one like C++ does:

        fn with_facet<F: Facet>(self, Arc<F>) -> Self;

    or it could be done using normal setter, because the borrow rules enforce the `Locale` being modified is not otherwise in use (which is the main reason the instances are immutable in C++ that does not have this).

* Wrapper interfaces for standard “facets”:

        fn numeric(&self) -> &Numeric;
        fn time(&self) -> &Time; // or DateTime? Temporal? Calendar? (see below)
        fn monetary(&self) -> &Monetary;
        fn collate(&self) -> &Collate;
        fn messages(&self) -> &Messages;

    I don't think there is much point in wrapper setters since that will not be used that often.

### Traits

* `Clone`

    `Locale` is manipulated by value, so `Clone` is needed and must be cheap (internally `Locale` will use pimpl via `Arc`).

### Static methods

* `fn global() -> Locale`

    Returns the application-wide default locale.

    TODO: Since locale is opt-in in Rust, the `global()` locale could be initialized to the system default automatically.

* `fn set_global(Locale)`

    Sets the application-wide default locale.

* `fn invariant() -> Locale`

    Returns the invariant (classic, "C") locale.

TODO: Constructors. Depends on what we do with the setters.
TODO: Do we want to implement `Default`? I think the ambiguity whether that means `global` or `invariant` suggests that **not**.

## The factory

Basically the factory just needs a

    fn make_locale(id: &str) -> Locale;

However several other functions will likely be needed e.g. to list available locales. Since different systems will implement this differently, it might be wrapped in a trait to enforce consistency at compile-time.

I am somewhat inclined to say that the `id` is what the operating system uses. This is `ll_CC@Opt.ENC` (`ll` is language ISO-639-1 code, `_CC` is country ISO-3166-1-alpha-2 code, `@Opt` is option and `.ENC` is encoding; all parts except the first are optional) on POSIX systems, `Language_Country` (`Language` is English name of language, `Country` is English name of country) on Windows and other variants on other system (NOTE: Android uses `ll-rCC` in file names, but I am not sure whether the `r` appears in the API).

TODO: Decide, whether we want to normalize to the POSIX format and/or to the CLDR format (`ll-Scrpt-CC`). We can probably add that later.

TODO: C++ only has one “invariant” locale, also called “classic” and identified with "C". However I believe .NET has “Invariant” and “Culture Neutral” locales and I am not sure whether they are different. Needs checking.

# Facets

Facets are the actual implementation of the locale-specific logic.

## The `Facet` trait

A base facet, that provides:

* Name of the locale for which this facet is created.
* Associated type for the invariant implementation.

### Definition

    trait Facet {
        type Invariant: Facet + Default;
        fn id(&self) -> &str;
        fn display_name(&self) -> &str;
        // TODO: language name, country name etc. (the above two are not fixed either)
    }

The point of Invariant associated type is that if the requested `Facet` is not in the `Locale`, something can be returned. The instance _may not_ (will not; I want to avoid having to lock it) in the `Locale`. Normally the invariant instance will be an empty struct anyway. It does not need any (non-const) data after all.

## The `Numeric` trait

### Functions

    fn format_int<I: std::fmt::Display>(&self, i: I, fmt: &str, out: &mut std::fmt::Format) -> std::fmt::Result;
    fn format_float<F: std::fmt::Display + std::fmt::LowerExp>(&self, f: F, fmt: &str, out: &mut std::fmt::Format) -> std::fmt::Result;

These are the two main function for formatting. They—and I have an almost complete prototype laying around already—first format whatever they are given using the standard `Display` trait and then massage it to the locale format by replacing symbols and inserting separators.

TODO: Here the format specification is just `&str`. Advantage is that that is freely extensible. Disadvantage is that it needs to be parsed, possibly over and over if formatting multiple numbers in the same way.

    fn digit(&self, i: u32) -> &str;
    fn group_separator(&self) -> &str;
    fn decimal_point(&self) -> &str;
    fn grouping(&self) -> &[u8];
    fn exp_digit(&self, i: u32) -> &str;
    fn exp(&self) -> &str;
    fn engineering_exp(&self) -> &str;

TODO: This is the information the formatting uses. I am not sure whether we want to export this. It does not seem to be necessary. On one hand I don't want to force the implementations to define too many things, on the other hand we know any implementation will have to have values for them and the formatting functions can have default implementation using these provided.

TODO: They all return `&str`. `char` might be simpler, on the other hand, `std::fmt::Formatter` only easily accepts `&str`s, but not `char`s.

TODO: Parsing functions. These will normalize the number from the locale-specific representation and delegate to `std::str::FromStr` for the type. I am not sure about the signature though, as I'd like the parsers to be reasonably composable, which the standard `FromStr` is not. They should be written to be easily usable with [nom](https://crates.io/crates/nom), but I am not sure `Locale` should depend on it.

## The `Time` trait

TODO: I am taking the names from POSIX/C/C++, but they are badly inconsistent. And this one seems particularly poorly chosen and would deserve some bikeshedding. Perhaps it would be better called `DateTime`? `Temporal`? `Calendar`?

### Functions

    fn format_instant<???>(&self, t: ???, fmt: &str, out: &mut std::fmt::Formatter) -> std::fmt::Result

TODO: Here I really don't know what the type should be. I see these options:

 - `std::time::SystemTime`, which would then be taken apart using [chrono](https://crates.io/crates/chrono) inside the implementation.
 - A trait we would define that would return the broken-down time (hour, minute, second, day-of-week, day-of-month, month, year, era etc.). We would provide implementation of it for `std::time::SystemTime`.

Similarly `format_duration` for `std::time::Duration` or suitable trait.

## The `Monetary` trait

This would look basically like `Numeric` (perhaps even deriving from it), except its formatting would take a `Display`able numeric value _and_ a currency code (ISO-4217). It would also implement somewhat different pattern specifications, because e.g. exponential format makes no sense here and there is an extra option of choosing between currency code (3 letters) and currency symbol.

## The `Collation` trait

This is rather straightforward. There would be:

    fn compare(&self, l: &str, r: &str) -> std::cmp::Ordering;
    fn transform(&self, s: &'a str) -> std::cow::Cow<'a, [u8]>;
    fn hash<H: std::hash::Hasher>(&self, s: &str, state: &mut H);

TODO: The result of `transform` should probably be treated as bytes (so `&[u8]`/`Vec<u8>`) rather than string, but I am not completely sure about this.

TODO: I am not sure how much the `hash` is actually useful in the rust's default `std::collection::HashMap`, because it does not take a hash functor and the `Hasher` it does take seems totally useless.

## The `Messages` trait

This should have a gettext-like interface:

    fn dcgetn(&'a self, domain: &str, ctxt: &str, msg: &'a str, msg_pl: &'a str, n: isize) -> std::cow::Cow<'a, str>;
    fn dcget(&'a self, domain: &str, ctxt: &str, msg: &'a str) -> std::cow::Cow<'a, str>;
    fn dgetn(&'a self, domain: &str, msg: &'a str, msg_pl: &'a str, n: isize) -> std::cow::Cow<'a, str>;
    fn dget(&'a self, domain: &str, msg: &'a str) -> std::cow::Cow<'a, str>;
    fn cgetn(&'a self, ctxt: &str, msg: &'a str, msg_pl: &'a str, n: isize) -> std::cow::Cow<'a, str>;
    fn cget(&'a self, ctxt: &str, msg: &'a str) -> std::cow::Cow<'a, str>;
    fn getn(&'a self, msg: &'a str, msg_pl: &'a str, n: isize) -> std::cow::Cow<'a, str>;
    fn get(&'a self, msg: &'a str) -> std::cow::Cow<'a, str>;

A gettext backend would be implemented as separate crate and provided as optional feature.

Another backend (e.g. i20n) could go wild with interpretation of `ctxt` and `msg`, but the feature that if the resource is not found `msg` is returned seems useful to me.

# Convenience traits

## `Localize` trait

Trait to simplify parsing and formatting types that have locale-dependent string representations.

TODO: Bikeshedding the names is seriously needed

### Functions

    fn locale_fmt_local(&self, fmt: &str, locale: &Locale, out: &mut std::fmt::Formatter) -> std::fmt::Result;
    fn fmt_local(&self, fmt: &str, out: &mut std::fmt::Formatter) -> std::fmt::Result;

These two functions format the invocant according to the locale rules using provided format string to formatter. Essentially they are just direct wrappers for the corresponding functions of the appropriate locale facet.

The first has explicit `Locale` parameter, the second uses `Locale::global()`.

And then there would be two helper functions:

    fn to_locale_local_string(&self, fmt: &str, locale: &Locale) -> String;
    fn to_local_string(&self, fmt: &str) -> String;

Essentially like `std::fmt::Display::to_string()`.

Only the `locale_fmt_local` needs to be implemented, the other three can have default implementations just delegating to that.

And parsing functions.

    fn parse_locale_local(in: &str, fmt: &str, locale: &Locale) -> Result<(&str, Self), (???, &str)>;
    fn parse_local(in: &str, fmt: &str) -> Result<(&str, Self), (???, &str)>;

The parsing functions should be done to be easily integrable into [nom](https://crates.io/crates/nom), which is the reason for the complex return type. The error type needs deciding.

And two helpers for consuming complete input:

    fn from_locale_local_string(in: &str, fmt: &str, locale: &Locale) -> Result<Self, ???>;
    fn from_local_string(in: &str, fmt: &str) -> Result<Self, ???>;

that must consume exactly the whole string and don't return the end position.

TODO: I am not sure how nom actually handles termination. If the input is "100", an int parser can parse it as 100, but if it is a stream, it can't know whether the next character won't be another digit, making it, say, 1002. The parsers should be done so as to behave the same.

## `Lexicographic` trait

TODO: Needs more thought for the name!

This will bring the `collate`, `transform` and `hash` methods of `Collate` facet to `&str` and `String`.

Not sure if it makes sense to provide the variants with explicit locale here since it won't save that much typing. Note that for the `Localize` trait they are needed as base of formatting, but I don't see anything using `Lexicographic` just yet.