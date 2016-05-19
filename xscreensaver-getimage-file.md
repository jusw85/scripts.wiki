Overrides xscreensaver-getimage-file in xscreensaver 

* xwinwrap
* conky
* compton


### Problem
Python 3

### Solution


`$HOME/.cache/xscreensaver/xscreensaver-getimage-alt.cache`

`xwinwrap -b -nf -ni -sp -st -ov -g 1920x1080+1920+0 -- /usr/lib/xscreensaver/glslideshow -root -zoom 100 -fade 1 -duration 5 -window-id WID`