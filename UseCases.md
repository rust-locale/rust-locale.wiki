# Simple use

## Description

An Ape Store application wants to warn the <del>monkey</del> <ins>ape</ins> that their banana(s) are about to expire and how much time they have left to consume them. In the user's native language. So given:

    let message = "Your {nbananas} banana will expire on {date}. You have {days} to eat them.";
    let message_plural = "Your {nbananas} bananas will expire on {date}. You have {days} to eat them.";
    let n: i32 = 5;
    let date: SystemTime = 2016-03-13T13:30Z; // handwave
    let days: = date.duration_since(SystemTime::now()).unwrap();

it wants to get output like

> Vašich 5 banánů projde 13.3.2016. Máte 2 dny abyste je snědli.

## Proposed code

    MsgFmt(ngettext("Your {nbananas} banana will expire on {date}. You have {days} to eat them.",
                    "Your {nbananas} bananas will expire on {date}. You have {days} to eat them.", n)).
        arg("nbananas", n, "").
        arg("date", date, "%x").
        arg("days", days, "%d").
        write_to(std::io::stdout());

## Open issues

* I consider the `.arg` chain reasonably ergonomic for start, but some macros similar to the ones for `std::fmt` would be nice.
* I used the full name of the `ngettext` function as taken from [GNU Gettext]. I am not sure what kind of aliases to provide; whether the `_` that is default in [GNU Gettext] or perhaps `_!` because unlike functions, macros can have variable number of arguments.
* There are two common styles of date and time format strings, [strftime] and [cldr 4.8]. The [strftime] ones are really restricted to `%c` for date+time, `%x` for date and `%X` for time, without much in the way of requesting short or long etc. format and the [cldr 4.8] require use of the “skeletons”, [cldr 4.2.6], which is quite a bit more work and can't be implemented well with the standard C library data alone.
* We need to come up with format strings for intervals. The [cldr 4.2.6] also has section about interval formats, but I have not studied it yet.

[GNU Gettext]: https://www.gnu.org/software/gettext/gettext.html
[strftime]: http://linux.die.net/man/3/strftime
[cldr 4.8]: http://www.unicode.org/reports/tr35/tr35-dates.html#Date_Format_Patterns
[cldr 4.2.6]: http://www.unicode.org/reports/tr35/tr35-dates.html#dateTimeFormats