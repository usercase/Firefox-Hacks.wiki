Since Firefox 67.0, we are able to run different Firefox installs side by side by default. With each install having its own user profile. 

From now, we can have for example at the same time 3 installations of Firefox completely separated : 
1. Personal
2. Work
3. Video Content

More details here : 
https://blog.nightly.mozilla.org/2019/01/14/moving-to-a-profile-per-install-architecture/

## Technical context
The situation you have to be in : 
- macOS 10.14.5 (probably works with any other macOS version)
- Firefox 67 and above

## Problem
The main issue is macOS, you have multiple installs of FF, it can't find the one you want as your default browser.

## Solution 
**Nature of the solution is to try to trick macOS behaviour.**

macOS seems to choose the last installation of FF in /Applications folder.

If the links are openning in the wrong install of FF, then move this specific app (1) file from /Applications to somewhere else (example: /Users/<You>/)

Try now, to open a link from a mail client or any other app. When the link opens in the FF install you want, you are good. Just move back the app (1) to /Applications like before.

Repeat by move the wrong 

This solution works even if you have 10 installs of FF on your Mac.
## 