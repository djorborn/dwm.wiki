# [focusonclick](http://dwm.suckless.org/patches/focusonclick/)

This is another must, in the past I have just commented out some line I forget but I gave this a tray and the patch worked.

This patch makes it so the focus won't follow the mouse unless you click on that client. 

# Update
This patched seemed to mess up my ability to resize and move floating windows so I am going back to my old way.
Comment out this in `dwm.c`...
```c
/* [EnterNotify] = enternotify, */
```

found [here](https://www.reddit.com/r/suckless/comments/apz54q/dwm_disable_focus_change_on_mouse_move/)