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

[cldr 2.6]: http://www.unicode.org/reports/tr35/tr35-general.html#Unit_Elements
[cldr 4.2.6]: http://www.unicode.org/reports/tr35/tr35-dates.html#dateTimeFormats
[cldr 4.8]: http://www.unicode.org/reports/tr35/tr35-dates.html#Date_Format_Patterns
[ECMA-402]: http://www.ecma-international.org/ecma-402/2.0/ECMA-402.pdf
[GNU Gettext]: https://www.gnu.org/software/gettext/gettext.html
[strftime]: http://linux.die.net/man/3/strftime

