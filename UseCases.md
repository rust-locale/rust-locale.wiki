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