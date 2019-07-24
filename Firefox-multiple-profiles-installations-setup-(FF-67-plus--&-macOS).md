Let's say you want 3 separated installs of FF : 

1. `Firefox.app` for your personal use
2. `Firefox-pro.app` for work
3. `Firefox-video.app` for wathing video online

Every new install of FF will cost you 200 Mo of your storage. Be careful if you are on a 128 Go drive.

## How to have multiple installs
1. Copy the `Firefox.app` file from the DMG to `/Applications`. 
2. Rename `Firefox.app` to `Firefox-pro.app`. 
3. Now and only now you can launch `Firefox-pro.app`. A new profile attached to `Firefox-pro.app` is created. **Do not try to change the name of `Firefox-pro.app`, you may loose your profile (ie all you datas)**
4. Repeat the 1., 2., 3. for the installation of `Firefox-video.app`

Now you are good.

## Make it nice
On macOS, you can change the icons of an application. Icon size should be 512 pixels.

1. Find a nice icon here : https://www.iconfinder.com/search/?q=firefox&maximum=512
2. Follow this guide : https://www.idownloadblog.com/2014/07/16/how-to-change-app-icon-mac/

## Sync between device
Let's say you have two mac. You want to sync the install `Firefox-pro.app` on your iMac with the install you have on a Macbook called `Firefox-work.app` (for syncing the name of app is not important). You must create a Firefox account with a specific email address like this : 

- Firefox account 1 for personal use : name.lastname@host.com for :
  - `Firefox.app` on iMac
  - `Firefox.app` on Macbook
- Firefox account 2 for work : name.lastname-pro@host.com for : 
  - `Firefox-pro.app` on iMac 
  - `Firefox-work.app` on Macbook
- Firefox account 3 for watching videos : name.lastname-fun@host.com for 
  - `Firefox-video.app` on iMac 
  - `Firefox-video.app` on Macbook

Now all your settings will sync between your macs ! 