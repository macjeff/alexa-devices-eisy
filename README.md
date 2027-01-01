# Alexa Devices

![Alexa Devices in the eisy-ui](alexa-screen.jpg)

**Do you want full control of your Alexas from your EISY?**

Alexa Devices connects every Echo on your Amazon account to your eisy programs, scenes and buttons. Anything you can ask Alexa to do, your house can now ask for you.

**New in 2.1: other plugins can have your Echo speak.** Alexa Devices now works directly with [Weather Warnings](https://github.com/macjeff/weather-warnings-eisy): your Echo says a sentence you type for each weather alert, in the room you choose. Nothing to set up in Alexa Devices; it works while the plugin is signed in. Requests older than two minutes are dropped so nothing is said late.

**New in 2.2: other plugins can choose which Echo speaks, by its name (for example Jeffs office) or by its number.** The Target list now shows every Echo with its number, like Jeffs office (11).

**Also: music nodes for Pandora, Apple Music and Amazon Music.** Save your favorite stations, playlists, artists or albums, pick an Echo or speaker group, then play, pause, resume, stop and skip from a program, scene or button. Pandora also has thumbs up and thumbs down. Start the music when you wake, stop it when you leave. Link each service in the Alexa app first.

**Run your Alexa routines.** Start any routine you already made in the Alexa app from an eisy program, scene or button. One press can run your whole Alexa setup.

**Are your Alexas online?** Each Echo has its own node showing Online or Offline. Write a program that tells you the moment one drops off.

**Watch alarms, timers and reminders.** Each Echo shows its next alarm, next timer and next reminder in minutes. Dim the lights when the bedtime alarm is near, or flash a light when the oven timer is almost done.

**Send any command you would say to Alexa.** Save up to 20 typed voice commands, such as "what time is it", and send them from your programs.

**And make your Alexas talk.** Save up to 20 of your own messages ("the garage door is open", "the washer is done") and have an Echo say or announce them. Play 41 built-in Alexa sounds by name for chimes and alerts.

**Ideas:** morning music when the bedroom motion sensor trips after 6 AM. Stop the music when the last light goes off. Run your "movie night" routine from a button. Get a push message when an Echo goes offline.

**Please note:** this uses Amazon's unofficial connection, the same method Home Assistant's Alexa Devices integration uses. If Amazon changes things, it can disconnect or stop working until the plugin is updated, and Amazon can limit or block it at any time. Announcing to all devices can be slow because Amazon limits requests. Not made or approved by Amazon, Pandora or Apple.

7-day free trial in the eisy plugin store, then $20. FULLY COMPATIBLE WITH NEW EISY PLUGINS.

**Nodes:** Announcements (speak or announce a saved message), Sounds (41 built-in Alexa sounds by name), Voice Commands (send a saved typed command), Routines (run an Alexa routine), and one node per Echo showing its next alarm, next timer and next reminder in minutes (the text label shows the time, or minutes left for a timer; None when nothing is set).

**Setup:** set up your Amazon account in an authenticator app first. Start the plugin and put your Amazon **email** and **password** in the settings. Then wait for a **new** code to appear in the authenticator app and put the 6-digit **code** in the code setting within about 30 seconds (Amazon needs 2-step verification with an authenticator app, text-message codes do not work), then save and restart the plugin **once**. **Wait about 2 minutes** and check the nodes. Do not restart again while it says Signing in. The login is saved on the eisy so the code is not needed again.

**Messages and commands:** add a setting named `say Dinner` with the words to speak, and `cmd Time` with a typed voice command like `what time is it`. Each becomes a choice in the Announcements and Voice Commands nodes, up to 20 of each.

**Target:** each of those nodes has a Target (All Devices or one Echo or speaker group). Use Set Target, then the action command. Announcing to All Devices can be slow because Amazon limits requests; use a speaker group when you can.

Amazon can change or block this unofficial connection, and it limits how often it can be used.

### Music: Pandora, Apple Music, Amazon Music
Link each service you use in the **Alexa app** first (More, Settings, Music & Podcasts). The Echo plays it with your own account there; this plugin never needs those passwords. Some services need their own subscription to pick songs and playlists.

Add a setting for each thing you want to pick from. The name starts with `pandora`, `apple` or `amazon`, and the value is what you would say after "play":

- `pandora Todays Hits` with value `Today's Hits station`
- `apple Workout` with value `my playlist Workout`
- `amazon Adele` with value `songs by Adele`

If the value is empty, the name is played. Up to 20 for each service. On the node, use **Set Echo** once, then **Play**.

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

### 2.2.1
- A repeating Amazon "Service Unavailable" warning in the log is now written once and retried hourly instead of every 5 minutes. Nothing else changes.

### 2.2.0
- Other plugins on your eisy can now choose which Echo speaks, by its name (for example Jeffs office) or by its number. The Target list now shows every Echo with its number.
- Your existing nodes and programs are unchanged.

### 2.1.1
- Maintenance update. Your existing nodes and programs are unchanged.

### 2.1.0
- Other plugins on your eisy can now ask Alexa Devices to speak a sentence on an Echo you choose. Weather Warnings 1.1 uses it to say your own sentence for each weather alert.
- Your existing nodes and programs are unchanged.

### 2.0.0
- New Pandora, Apple Music and Amazon Music nodes: play your own saved stations, playlists, artists or albums on an Echo or speaker group.
- Pause, resume, stop, next and previous; Pandora also has thumbs up and thumbs down.
- Your existing nodes and programs are unchanged.

### 0.2.1
- The sign-in message now says to wait up to 2 minutes and not to restart, instead of showing an old email and password message.
- First sign-in steps added to the settings help.

### 0.2.0
- First store release.
- Announcements, sounds, voice commands and routines from eisy programs.
- Each Echo shows its next alarm, timer and reminder.
