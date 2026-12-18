# Alexa Devices

![Alexa Devices in the eisy-ui](alexa-screen.jpg)

Controls the Echo devices on your Amazon account through Amazon's cloud (unofficial, the same method Home Assistant's Alexa Devices integration uses).

**Nodes:** Announcements (speak or announce a saved message), Sounds (41 built-in Alexa sounds by name), Voice Commands (send a saved typed command), Routines (run an Alexa routine), and one node per Echo showing its next alarm, next timer and next reminder in minutes (the text label shows the time, or minutes left for a timer; None when nothing is set).

**Setup:** set up your Amazon account in an authenticator app first. Start the plugin and put your Amazon **email** and **password** in the settings. Then wait for a **new** code to appear in the authenticator app and put the 6-digit **code** in the code setting within about 30 seconds (Amazon needs 2-step verification with an authenticator app, text-message codes do not work), then save and restart the plugin **once**. **Wait about 2 minutes** and check the nodes. Do not restart again while it says Signing in. The login is saved on the eisy so the code is not needed again.

**Messages and commands:** add a setting named `say Dinner` with the words to speak, and `cmd Time` with a typed voice command like `what time is it`. Each becomes a choice in the Announcements and Voice Commands nodes, up to 20 of each.

**Target:** each of those nodes has a Target (All Devices or one Echo or speaker group). Use Set Target, then the action command. Announcing to All Devices can be slow because Amazon limits requests; use a speaker group when you can.

Amazon can change or block this unofficial connection, and it limits how often it can be used.

## Before you start

An Amazon account with 2-step verification through an authenticator app, and at least one Echo device.

## Settings (configuration page)

- **email** and **password**: your Amazon account. Entered by you, kept only in this plugin's settings on the eisy.
- **code**: the 6-digit code from your authenticator app. Needed only the first time (or if Amazon asks you to sign in again). Amazon must have 2-step verification set to an authenticator app, text messages do not work.
- **say ...**: each setting named `say Something` is a message the Announcements node can speak or announce. The value is the words.
- **cmd ...**: each setting named `cmd Something` is a typed voice command, like `what time is it`.

Up to 20 messages and 20 commands.

- **ignore**: devices you do not want as nodes. Type parts of their names, separated by commas, for example `kitchen, old show`. Matching nodes are removed at the next refresh. Leave empty to show everything.

**Note:** this uses Amazon's unofficial app connection. Amazon can change or block it at any time.

## Changelog

### 0.2.1
- The sign-in message now says to wait up to 2 minutes and not to restart, instead of showing an old email and password message.
- First sign-in steps added to the settings help.

### 0.2.0
- First store release.
- Announcements, sounds, voice commands and routines from eisy programs.
- Each Echo shows its next alarm, timer and reminder.
