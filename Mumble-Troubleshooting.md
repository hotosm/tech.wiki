HOT runs [Mumble server](http://talk.hotosm.org) for meetings. Intended for HOT and OSM meetings and communication. Report any issues to sysadmin@hotosm.org.

Server details: 
* Address: talk.hotosm.org
* Port: 64738
* username: choose during login

## Tips for ensuring good audio

### Mobile apps

For both the official iOS app and any android versions -- please go to Preferences/Settings before you login and configure Transmission to **Push-to-talk**.

### Desktop 

Use the Audio Wizard to set up your audio and configure Push-to-Talk. 

More setup and information here: https://wiki.openstreetmap.org/wiki/Mumble

## How to fix wrong certificate issue if you cannot login
When using [HOT's Mumble server](http://talk.hotosm.org), you can register your username so that no other user can log in with that username. When you register, you create a certificate on your computer and can only use that computer to sign in with that username. When you switch or replace your computer, you may run into a wrong certificate issue that does not allow you to sign in with that username.

Andrew Buck has been kindly helping keep the Mumble server running smoothly. Please contact him for any advanced questions.

Below are a few steps that need to happen to fix: 

1. Log onto IRC, Slack, or send an email to [sysadmin@hotosm.org](mailto:sysadmin@hotosm.org) and let them know you're having issues with your certificate. Include the username you were using.
2. A Mumble administrator needs to clear your certificate from the server. This can be done via the Mumble app (not via the backend). 
3. They will remove the existing certificate and then let you know this was completed.
4. You should then be able to login now again with Mumble and you can re-register your username. 

If you previously had private room access, for example to the HOT Board Meeting room, then your access will be removed with the certificate is cleared. You will need to re-register your account before you can be granted private room access again.