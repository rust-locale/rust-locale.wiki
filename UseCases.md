# Simple format output

An Ape Store application wants to warn the <del>monkey</del> <ins>ape</ins> that their banana(s) are about to expire and how much time they have left to consume them. In the user's native language. So given:

    let message = "Your {nbananas} banana will expire on {date}. You have {days} to eat them.";
    let message_plural = "Your {nbananas} bananas will expire on {date}. You have {days} to eat them.";
    let n: i32 = 5;
    let date: SystemTime = 2016-03-13T13:30Z; // handwave syntax
    let days: = date.duration_since(SystemTime::now()).unwrap();

it wants to get output like

> Vašich 5 banánů projde 13.3.2016. Máte 2 dny abyste je snědli.

## Proposed code

    msg_fmt(ngettext("Your {nbananas} banana will expire on {date}. You have {days} to eat them.",
                     "Your {nbananas} bananas will expire on {date}. You have {days} to eat them.", n)).
        arg("nbananas", n).
        argfmt("date", date, "yMd").
        argfmt("days", days, "1d").
        write_to(std::io::stdout());

The `msg_fmt` function would instantiate a formatting class `MsgFmt`, basically similar to `std::fmt::Format`, but working with dynamic strings.

The format strings are provided with the arguments not to bother translators with them.

All the arguments are also named, with strong suggestion to use descriptive names that will give the translators idea what is going to be substituted and also to make it obvious how to reorder the parameters when needed.

## Open issues

* I consider the `.arg` chain reasonably ergonomic for start, but some macros similar to the ones for `std::fmt` would be nice.
* I used the full name of the `ngettext` function as taken from [GNU Gettext]. I am not sure what kind of aliases to provide; whether the `_` that is default in [GNU Gettext] or perhaps `_!` because unlike functions, macros can have variable number of arguments.
* There are two common styles of date and time format strings, [strftime] and [cldr 4.8]. The [strftime] ones are really restricted, as far as locale-dependent formats go, to `%c` for date+time, `%x` for date and `%X` for time, without much in the way of requesting short or long etc. format. The [cldr 4.8] require use of the “skeletons”, [cldr 4.2.6], which is quite a bit more work and with standard library data alone we are limited to the three options it provides anyway.
* We need to come up with format strings for intervals. Likely we'll have to dabble in [cldr 2.6] and it has no support from standard C library. We might pass on this for the first round (the user can always calculate the number and include the “days” in the message, though it will in the above case require separate case with separate count in the above case.

[cldr 2.6]: http://www.unicode.org/reports/tr35/tr35-general.html#Unit_Elements
[cldr 4.2.6]: http://www.unicode.org/reports/tr35/tr35-dates.html#dateTimeFormats
[cldr 4.8]: http://www.unicode.org/reports/tr35/tr35-dates.html#Date_Format_Patterns
[ECMA-402]: http://www.ecma-international.org/ecma-402/2.0/ECMA-402.pdf
[GNU Gettext]: https://www.gnu.org/software/gettext/gettext.html
[strftime]: http://linux.die.net/man/3/strftime

# Unusual translator requests

However the translator to Orangutaneese absolutely insists that writing the date with numeric month looks awful and so does spelling out the number one in the singular sentence.

## Proposed code

The translator can simply do

    # Using numerical month looked silly here and so did the "1" in singular.
    #: Simple format output:1
    #, python-brace-format
    msgid "Your {nbananas} banana will expire on {date}. You have {days} to eat them.",
    msgid_plural "Your {nbananas} bananas will expire on {date}. You have {days} to eat them."
    msgstr[0] "Ook. Ook. {date:yMMMMd} Ook! Ook? Ook. Ook. Ook? Ook. Ook? {days} Ook! Ook!"
    msgstr[1] "Ook. {nbananas} Ook? Ook. {date:yMMMMd} Ook! Ook? Ook. Ook. Ook? Ook. Ook? {days} Ook! Ook!"

The `{date:yMMMMd}` overrides the date format string to `yMMMMd`.

The placeholders may be omitted when they are not needed.

## Open issues

* I am not sure `msgfmt` won't blow up checking the `python-brace-format` with omitted or changed placeholders. We can also try using `pocompile` from [translate toolkit](http://toolkit.translatehouse.org/) or write our own compiler with appropriate checks.

# Simple value formatting

A GUI clock widget wants to display current date and time in format the user is normally used to see. So given:

    let now: SystemTime = 2016-03-11T17:20:42Z; // handwave syntax

it wants to put a label on the widget looking like

> Pá 11. březen 2016, 18:20:42 SEČ

Notice that the `now` value is given as UTC (`Z` suffix indicates UTC), but the printed value is UTC+1, a.k.a. Central European Time.

## Proposed code

    widget.set_text(now.to_local_string("yMMMMdwjms"));

The `to_local_string` would be one of convenience methods defined via trait for common types that have locale-dependent formatting. There would be variants writing to `std::fmt::Formatter` and returning string times having locale parameter and using the user default locale. That trait would also be used by the `MsgFmt` class.

## Open issues

* The comments about format strings from previous use-case apply.
* We might consider allowing a format specification structure instead of just string, somewhat like the `NumberFormat` and `DateTimeFormat` of the [ECMA-402]. Disadvantage is that different types will need different specification and that it will be more difficult to extend.
* Where do we store the local timezone? I am inclined to think we should attach it to the locale, because otherwise the time formatting would need to go to another configurable value. It does, however, somewhat complicate building the `Locale` as the usual language+country does not define it.

# Users in multiple locales

The Most Forumy Forum engine needs to show messages to the user, with time of delivery, in their own time-zone and their own convention for writing dates and times.

For each user it has:

    struct User {
        name: String,
        locale: String, // like "cs-CZ"
        timezone: String, // like "Europe/Prague"
    }

    struct Message {
        from: String,
        date: SystemTime,
        text: String,
    }

and a string template like

    "<h2>From {name} on {date}:</h2><p>{text}</p>"

and it needs to generate something like

> `<h2>Franta Vopička ti 11.3.2016 20:19 napsal:</h2><p>Nazdar!</p>`

## Proposed code

    let spec = LocaleSpec::new(user.locale).with_timezone(user.timezone);
    let locale = new_locale_for_spec(spec);
    let text = locale.msg_fmt(gettext("<h2>From {name} on {date}:</h2><p>{text}</p>")).
        arg("name", msg.from).
        arg("date", msg.date).
        arg("text", msg.text).to_string();

With heavy handwaving about what the building sequence should actually look like.

## Open issues

* Naming. While all the names above are open to discussion, here I have particular problem coming up with something sane.
* The handwaved `new_locale_for_spec` is not a method of either the spec nor the `Locale` because I imagine there may be multiple implementations with different feature set (see further use-cases (when I write them down)). But it would probably still make sense to make the default constructor that most will use to be method in one of them; there is nothing stopping alternate ones from being defined externally.
* I am not sure how open-ended the `LocaleSpec` needs to be. Besides the timezone, which is specified differently than locales (in most locales it still has a good default though, because most countries only use one timezone), there may be other, rarely used, categories that we may be interested in supporting optionally or eventually. For example, GNU LibC has categories `LC_MEASUREMENT` (defines just one flag whether metric or imperial units should be used) and `LC_PAPER` (defines width and height of default paper) and most other systems probably don't. And I am not sure how likely it is to run across other, similar options.

# Values in multiple locales

The web timetable search and ticket booking system for Feline Airways needs to display departure and arrival times in respective local timezones, but otherwise using the user's usual conventions.

## Proposed code

???

## Open issues

* **!!!!** Now this is the place where I am really at loss, but it is one that will have to shape the separation of roles between the components of the `Locale`. The thing is that I would like to avoid rebuilding the `Locale` completely due to the small change in `LocaleSpec` when the only facet that cares is time. But either the `time` needs to be rebuilt, or the spec needs to be passed to every operation (it can't be easily rebound, because the facets must be `Sync` and that should usually mean immutable).
    * Note: The `facets` are sub-objects that implement individual functions of the `Locale` like formatting numbers (numeric facet), formatting dates and times (time facet), collating (collate facet) etc.
* Hm, actually, I've made this case as case where subtle modifications of the locales would be called for, but in fact the timezones would simply be provided together with the timestamps.
* While this might delete the concern for recombining the facets with some modification, the approach it suggests, having the actual formatting in the trait defined for the formatted type and the facets only providing the necessary data, might still prove simpler.

# Unusual categories

The Massively Multiuser Flying Pig Simulator deals a lot with distances, speeds, altitudes, weights and consumed potatoes. Knowledgeable of the benefits of [dimensional analysis], they use [units] (or maybe [quant]; imagine it's been finished), and as any good physicist they do their calculation in [SI](http://jsbsim.sourceforge.net/). However, those pesky Americans insist on wanting to see miles for distance and feet for height. So they need some way to display units in locale-dependent units. E.g. given

    let altitude = 2326 m;
    let speed = 22.4 m/s;
    let distance = 552.8 km;

they need to display:

> Altitude: 7631 ft
> Speed: 50.1 mph
> Distance: 343.5 mi

## Proposed code

The `locale` does not know anything about distances and speeds, but fortunately [units] knows about `locale`. It defines an extension facet, `Units`, that can be added to the `Locale` instance:

    Locale::set_global(units::extend_locale(Locale::global()));

and then

    altitude.to_local_string("base,0d");
    speed.to_local_string("large,h,3s");
    distance.to_local_string("large,4s");

absolutely, totally handwaving over the possible formats as there are actually many options to choose from here. But the format is **not** part of this proposal. Only the ability to define it in another crate is.

The units library creates an object, implements a `Facet` trait for it and creates the extended locale by calling something like:

    locale.with_facet(units);

## Open issues

* How does the units library inspect the locale to find out whether to use metric or imperial/US customary units and which language to use (the abbreviations are generally the same in all languages that use the latin script, but languages using different scripts usually use abbreviations in that script).
* Does the `Units` facet defined by the units library get and hold direct references to the other facets from the locale it needs like numeric to format the numeric value and messages to get appropriate unit abbreviations or does it always work with the complete `Locale` object and pull them as needed?
* And does it even refer to them directly, or does it use the `to_local_string` and similar methods of the numeric type?
* And can it even refer to them directly or does it need to use the trait, because that's where the actual implementation lives? That would make it harder to add extended formatting (the argument would always have to be wrapped), but it would make it easier to modify the locale, since the unit selector, or e.g. the timezone, would always be referred to directly.

# Unusual values to unusual categories

As if that was not enough, there are some users who insist that altitudes should be in feet, distances in *nautical* miles and speeds in *knots*. There is no damn country where they would be using such insane units, so why the hell do the users want them? Well, it turns out that units used may also depend on field on endeavour and there is one related to the topic of this application that [happens to use them](http://aviation.stackexchange.com/q/2572/524).

## Proposed code

    Locale::set_global(units::extend_locale_units(Locale::global(), units::naval));

Well, handwaving. Does not matter. The point is that units simply need to allow specifying this in their extension `Units` facet. This shouldn't add new requirements to `Locale` over previous use case.

## Open issues

* It is an extension, but the principle is the same as for the other not strictly language- or country-related categories like timezone or paper. Or the other way around, the timezone and paper could just use similar setters.

[dimensional analysis]: https://en.wikipedia.org/wiki/Dimensional_analysis
[units]: https://crates.io/crates/units
[quant]: https://crates.io/crates/quant

# Formatting money

A financial package needs to print money amounts, with currency and appropriate format.

## Proposed code

    msg_fmt("... {price} ...").arg("price", (value, "CZK")).to_string()

The formatting will call `locale.monetary().format(value, currency, fmt, out)`, where the value is the raw number and the currency is a [ISO-4217] code.

## Open issues

* For what, if any, type should the formatting trait be defined? We should probably provide some simple tuple-struct and leave the rest on any package that provides some advanced monetary type.
* How do we represent the [ISO-4217] code? `&str` is rather inefficient, because it is 2 pointers pointing to mere 3 bytes. So I am leaning towards defining a type that will be just `[u8;3]` inside and convertible to/from string.
* Should the `monetary()` facet format the `value` itself, i.e. refer to a `Numeric` instance internally, or should it provide a format that will be run through `monetary` by the calling formatting trait? More on this in the next use-case.

[ISO-4217]: https://en.wikipedia.org/wiki/ISO_4217

# Special formatting

A banking application wants to print transfer orders and it needs to print the amount in _words_ there (and often also without intervening spaces). This is a tamper-resistant feature as adding something to a number can sometimes be done inconspicuously but doing the same with words is harder and takes a lot of space (which is usually crossed-out around the original value).

So given, say

    let value = (2368, CZK));

it needs to get

> dvatisícetřistašedesátosm Korun českých

## Proposed code

The standard locale implementation will probably not support this, both because it is extra work, because it is very niche feature and because it requires extra data. So the package will need to first install an extension in its locale instance:

    let ext_num = extended_numeric(Locale::global());
    let ext_mon = extended_monetary(ext_num);
    Locale::set_global(Locale::global().with_facet(ext_num).with_facet(ext_mon));

and then use the normal formatting, with appropriate format specification.

## Open issues

* The combining of monetary and numeric. Monetary defines the format (most currencies should be formatted with exactly 2 decimal digits, but some with 3 or 0; also negative numbers are written specially, e.g. in parenthesis, in many countries) and the currency symbols, but eventually it delegates formatting the number to the numeric facet.

    * If the `Monetary` facet refers to the `Numeric` facet internally, both facets have to be overridden during set up in this use-case, though the `Monetary` does not really change beyond referring to different `Numeric` instance. However for use it is easier.
    * Or the `Monetary` facet could just return format to be used with `Numeric` facet and the formatting trait will have to combine them. This makes them more orthogonal, but might limit the functionality (I am not sure there is no locale where general numbers and money amounts use different grouping).
        * Perhaps a better option would be to have the `Monetary` facet initialize a `MsgFmt` instance. That might be the most flexible solution. This idea would also apply to the `Time` facet. Problem is that I have an idea for avoiding allocation by chaining temporaries with the `MsgFmt::arg` methods that does not allow returning `MsgFmt` object with arguments.
        * Of course the `Monetary` facet might simply ask for the whole `Locale` reference and pick out what it needs. This would allow it to use the `MsgFmt` machinery internally without having to pass it and therefore deal with having to allocate the chain of arguments somehow.