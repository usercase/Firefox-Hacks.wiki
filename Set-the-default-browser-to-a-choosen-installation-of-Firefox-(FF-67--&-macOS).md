Since Firefox 67.0, we are able to run different Firefox installs side by side by default. With each install having its own user profile. 

From now, we can have at the same time 3 installations of Firefox completely separated.
For example, you can find in your `/Applications` folder : 
1. `Firefox.app` for your personal use
2. `Firefox-pro.app` for work
3. `Firefox-video.app` for wathing video online

If you want to know how to create separated installs of FF on your mac, please read this [page](https://github.com/usercase/Firefox-Hacks/wiki/Firefox-multiple-profile-installation-setup-(67-and-above))

More details here : 
https://blog.nightly.mozilla.org/2019/01/14/moving-to-a-profile-per-install-architecture/

## Technical context
The situation you have to be in : 
- macOS 10.14.5 (probably works with any other macOS version)
- Firefox 67 and above

## Problem
The main issue is macOS, you have multiple installs of FF, it can't find the one you want as your default browser.

## Solution 
**Nature of the solution is to trick macOS behaviour.**

macOS seems to choose the last installation of FF in `/Applications` folder.

If the links are opening in the wrong install of FF

1. Move this specific app (A) file from `/Applications` to somewhere else (example: `/Users/<You>/`)

2. Try now to open a link from a mail client or any other app. When the link opens in the FF install you want, you are good, just move back the app (A) to `/Applications` like before.

**If you have 3 installs and more**

And your links are opening the wrong FF install just repeat the step 1. and 2. with this specific app.

This solution works even if you have 10 installs of FF on your Mac.

## Firefox Update 
When Firefox automatically update, you are going to loose your default browser. The first FF install to update will become the new default browser.

To avoid that, just make sure your default install has auto-update ON. The other installs will have auto-update OFF.

## Remark
You may notice in `System Preferences > General > Default web browser` the wrong name of the install. Don't worry, macOS is having problem displaying the right install. If you followed the instrcutions above, you are good.