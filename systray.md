# [systray](https://dwm.suckless.org/patches/systray/)

This is a must have for me, I know GNOME is trying to get users to let go of this windows inspired idea but I use Google Hangouts for a phone and though Mega-CMD is amazing I find Megasync pretty convenient for now.

First patch to give me an issue. It works perfect on a clean copy of DWM so its another patch that is causeing the issue. Not to bad though, only three out of five.

```sh
dwm$ patch -p1 < ~/dwm-systray-20190208-cb3f58a.diff
patching file config.def.h
patching file dwm.c
Hunk #1 FAILED at 57.
Hunk #2 succeeded at 142 (offset 1 line).
Hunk #3 succeeded at 177 (offset 2 lines).
Hunk #4 succeeded at 198 with fuzz 1 (offset 2 lines).
Hunk #5 succeeded at 225 with fuzz 2 (offset 8 lines).
Hunk #6 succeeded at 244 (offset 9 lines).
Hunk #7 FAILED at 274.
Hunk #8 succeeded at 477 (offset 21 lines).
Hunk #9 succeeded at 520 (offset 21 lines).
Hunk #10 succeeded at 555 (offset 21 lines).
Hunk #11 succeeded at 653 (offset 21 lines).
Hunk #12 succeeded at 738 (offset 21 lines).
Hunk #13 succeeded at 786 (offset 21 lines).
Hunk #14 succeeded at 823 (offset 21 lines).
Hunk #15 succeeded at 834 (offset 21 lines).
Hunk #16 succeeded at 871 (offset 21 lines).
Hunk #17 succeeded at 960 (offset 21 lines).
Hunk #18 succeeded at 1004 (offset 21 lines).
Hunk #19 succeeded at 1118 (offset 21 lines).
Hunk #20 succeeded at 1206 (offset 21 lines).
Hunk #21 succeeded at 1336 (offset 21 lines).
Hunk #22 succeeded at 1397 (offset 22 lines).
Hunk #23 succeeded at 1418 (offset 22 lines).
Hunk #24 succeeded at 1498 (offset 22 lines).
Hunk #25 succeeded at 1610 (offset 32 lines).
Hunk #26 succeeded at 1659 (offset 38 lines).
Hunk #27 succeeded at 1751 (offset 41 lines).
Hunk #28 FAILED at 1721.
Hunk #29 succeeded at 1774 (offset 45 lines).
Hunk #30 succeeded at 1930 (offset 68 lines).
Hunk #31 succeeded at 2038 (offset 70 lines).
Hunk #32 succeeded at 2060 (offset 70 lines).
Hunk #33 succeeded at 2253 (offset 79 lines).
Hunk #34 succeeded at 2436 (offset 80 lines).
Hunk #35 succeeded at 2499 (offset 80 lines).
3 out of 35 hunks FAILED -- saving rejects to file dwm.c.rej
```

Fixed it up no problem, good , search , copy, paste