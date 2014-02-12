## Install

* Growl for [OSX](http://growl.info/)
* Growl for [Windows](http://www.growlforwindows.com/)

## Configure Growl

If Growl runs on the **same** PC as SickBeard:

  * No action is required as Growl will accept local requests without any modifications.

If Growl runs on a **different** PC than SickBeard:

  * Go to the **Security** panel, enable `Allow network notifications`.

  * Go to the **Security** panel, add at least one password.

## Configure SickBeard

* Go to Config > Notifications > Growl and check `Enable`

* Enter the IP:Port of the PC running Growl, the default port is `23053`.

If Growl runs on the **same** PC as SickBeard:

  * Leave the Growl Password blank.

If Growl runs on a **different** PC than SickBeard:

  * Enter the Growl Password using a password from the Security panel in Growl.

* Click `Register Growl` to test and verify, and click `Save Changes` when done.

> Once you have **Registered** SickBeard with Growl you can customize each Notification Type by going to the `Application > SickBeard` panel in Growl.