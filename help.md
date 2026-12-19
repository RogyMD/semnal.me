---
title: Help
description: How to use Semnal on iPhone, what it can do, and what it cannot do.
permalink: /help
extra_css: /assets/css/help.css
---

# Semnal Help

**In danger now? Call your local emergency number.** Semnal does not call or alert the police or any other emergency service.

<nav class="toc" aria-label="Contents" markdown="1">

1. [What Semnal does, and what it does not do](#what-it-does)
2. [Your first signal](#first-signal)
3. [Stop an alarm, and "I'm safe"](#stop)
4. [Your people](#people)
5. [When someone alerts you](#receive)
6. [SMS and Critical SMS](#sms)
7. [Recordings and cloud storage](#recordings)
8. [Other ways to start a signal](#start)
9. [Guard](#guard)
10. [Fake call](#fake-call)
11. [Free and Pro](#pro)
12. [A new iPhone and the account key](#new-iphone)
13. [Problems and answers](#problems)
14. [Contact](#contact)

</nav>

## 1. What Semnal does, and what it does not do {#what-it-does}

A **signal** is a button you set up before you need it. When you start it, it can:

- play a siren or speak a text
- flash the torch and the screen
- record sound and video
- tell the people you chose, with your message and where you are

You choose which of these each signal does. A signal that is running is also called an alarm.

What it does not do:

- **It does not call or alert the police or emergency services.** The green phone button on the main screen starts a call to your emergency number. You confirm the call yourself.
- **It cannot promise that a message arrives.** Push notifications need the internet. SMS needs your phone network.
- **It stops if you force-quit the app or switch the iPhone off.** No app can prevent that.

<div class="warn" markdown="1">

**Flashing light can trigger seizures in people with photosensitive epilepsy.** Help, Stroboscope and some other signals flash. To stop a signal from flashing, edit it and set **Torch** and **Screen** to **Off** or **Steady**.

</div>

## 2. Your first signal {#first-signal}

The main screen has four signals to begin with: **Help**, **Silent help**, **Check-in** and **Record**. **All signals**, at the bottom left, has more.

{% include shot.html src="main" alt="The Semnal main screen with four large signal buttons, and the green call button at the bottom." caption="The main screen. One tap starts a signal." %}

Do this on the first day:

1. Open **Settings** (the gear), then **Profile**, and type your **Display name**. Your people will see it.
2. In **Settings → Alerts → Stop gesture**, record your own stop gesture.
3. In **Settings → Alerts**, check the **emergency number**. It follows the country you are in, or is 112 when that is not known. A number you type stays as it is.
4. Add the people you want to tell. See [Your people](#people) and [SMS](#sms).
5. Test each signal you plan to use.

**To test a signal,** touch and hold its button and choose **Test**. The test runs for 10 seconds and stops by itself. It makes real sound and light. It sends a silent test notification to your people and no SMS.

**To change a signal,** touch and hold its button and choose **Edit**.

{% include shot.html src="form" alt="The edit screen of a signal, with its title, color, countdown and sound settings." caption="Each signal has its own sound, light, recording and message." %}

Good to know:

- **Countdown** gives you time to cancel a signal you started by mistake, up to 3 minutes. Cancelling needs Face ID or your passcode. Most signals start with no countdown.
- **Volume** in a signal sets the iPhone's own volume when the signal starts. Semnal does not put it back afterwards.
- The siren is loud. Do not hold the iPhone near anyone's ear.

## 3. Stop an alarm, and "I'm safe" {#stop}

To stop an alarm, do one of these:

- Draw your **stop gesture** across the face on the screen.
- Tap **Stop with Face ID**. Your passcode works too.

{% include shot.html src="alarm" alt="The screen of a running alarm, with the face for the stop gesture and the list of people who are told." caption="A running alarm. The list shows who has been told." %}

After 5 wrong gestures, the gesture is ignored for 30 seconds. Face ID still works.

The stop gesture is a convenience, not strong security. Anyone who watches you can learn it.

**Stopping an alarm does not say that you are safe.** To say it:

1. Tap **I'm safe** at the top of the main screen.
2. Confirm with Face ID or your passcode.
3. If your last alarm sent an SMS, Messages opens with the text filled in. Press **Send**.

The people told by your last alarm then see that you are safe.

## 4. Your people {#people}

Your people get a push notification when you start a signal. They need an iPhone with Semnal. For someone without Semnal, use [SMS](#sms).

**Sending push notifications in a real alarm needs [Semnal Pro](#pro).** Receiving them is free.

**To alert someone,** scan their code:

1. Ask them to open **Settings → Profile → My QR code** in Semnal on their iPhone.
2. Point your iPhone's camera at the code and open the link.
3. Semnal asks if you want to add them. Confirm.

{% include shot.html src="qr" alt="The My QR code screen with a QR code and switches for push notifications and SMS." caption="The person who wants to be alerted shows their code. The code in this picture only opens semnal.me." %}

A code works once, for 10 minutes. If it is too old, tap **Make a new code**. If they are not with you, they can tap **Send the link instead**.

After you add someone, Semnal can ask them to alert you too. You get their signals only after they switch you on.

You can alert up to 25 people. The list is in **Settings → Alerts → Push Notification**:

- **People I alert** are told when you start a signal with **Push Notification** on.
- **People who alert me** can wake you. Turn a switch off to stop that. They are told that you did.

{% include shot.html src="people" alt="The Push Notification screen with the lists People I alert and People who alert me." caption="Your people, with a switch for each one." %}

Inside a signal, **Send notification to** lets you choose all of your people or only some.

**What you see during an alarm**

| On the screen | What it means |
| --- | --- |
| Sent | The notification is on its way. |
| Delivered | It reached their iPhone. |
| Seen | They opened it. |
| Checked in | They saw it and asked for no more reminders. |
| Calling Police | They tapped the call button. Semnal cannot know if the call went through. |
| Alerts off | They switched your alerts off. |
| Failed | It was not sent. Tap **Retry**. |

Without internet, nobody is told until the connection is back. The alarm screen says so.

## 5. When someone alerts you {#receive}

You get a notification that says who needs help. Open it to see their message, where they are if they share it, and any recordings.

{% include shot.html src="received" alt="An alarm received from Alex, with a red bar, a map and a button to call the emergency number." caption="An alarm from someone else." %}

1. Read what happened and where they are. **Open in Maps** shows the way.
2. Call them or go to them if that is safe. If they are in danger, call the emergency number. The call button uses **your** emergency number, so check it if they are in another country.
3. Tap **Got it, stop alerting me** to stop the reminders for this alarm. They see that you checked in.

They can see that you opened the alarm, and when you tap the call button. The people who are told do not see each other.

What the colours mean:

- **Red:** they need help.
- **Amber:** their iPhone has not reported for more than two minutes, or the alarm ended. It may have no network, no battery, or be switched off.
- **Green:** they confirmed that they are safe.
- **Grey:** it was only a test.

**An alert does not sound on a silenced iPhone.** It comes as a Time Sensitive notification, which can come through a Focus. Keep the ringer on if someone counts on you.

Alarms from others are kept for 7 days in **History**.

## 6. SMS and Critical SMS {#sms}

SMS is free and works for people who do not have Semnal. You can add up to 25 numbers.

1. Open **Settings → Alerts → SMS**.
2. Tap **Add from Contacts** or **Type a number**.
3. Edit each signal that should text them, and switch **SMS** on.

When the alarm starts, Messages opens with the numbers and the text filled in. **You must press Send.** The text has your message, the time and, if **Insert location** is on, a map link. To send another one later, tap **Send another SMS** on the alarm screen.

**Critical SMS** sends the text by itself, without a tap. You switch it on in **Settings → Alerts → SMS**.

- iOS asks you to allow each number, and takes only a limited number of them.
- It goes **only while the iPhone is locked or you have left the app.** While Semnal is on the screen, nothing goes by itself.
- It repeats as set in **Repeat every**, at most once a minute, up to the limit in **Most per signal**.

Your mobile plan may charge for every SMS. A test never sends an SMS.

## 7. Recordings and cloud storage {#recordings}

A signal with **Audio** or **Video** on records when the alarm starts. **REC** on the alarm screen shows that it is recording.

- **Recording stops at the limit in Max Recording.** It is 2 minutes unless you change it. The longest choice is **No limit**. The alarm goes on.
- **Keep Semnal open for video.** iOS turns the camera off when the iPhone is locked or another app is in front. Sound keeps recording.
- Recording stops by itself when the iPhone is almost full. The alarm goes on.
- With **Save to Photos** on, full-size videos go to Photos. A small copy is kept in **History**. Sound on its own is kept only in History.

**To send recordings to your people,** edit the signal and switch on **Push Notification**, then **Attach audio** or **Attach video**. This needs [Semnal Pro](#pro). Each recording is sent when it is finished. Without internet, recordings wait on your iPhone and are tried again for up to a day.

Your people can play, save and share what they get. A copy they save stays with them.

**Cloud storage** holds 500 MB for sound and video together. Recordings are deleted from the server after 7 days. When it is full, new recordings stay on your iPhone and are not sent. To make room:

1. Open **Settings → Data → Cloud storage**.
2. Under **Shared**, choose the recordings and delete them. The copies on your iPhone stay.

To free space on the iPhone itself, use **History → Free up space on this iPhone**. Deleting there cannot be undone.

The law on recording other people is different from place to place. You are responsible for following it.

## 8. Other ways to start a signal {#start}

Every way below waits for the signal's own countdown.

**Siri.** Say "Start a signal with Semnal". Siri can also open Guard ("Start Guard with Semnal") and the fake call ("Start a fake call with Semnal").

**Action Button, Lock Screen and Control Center.** Semnal has two controls: **Signal** and **Guard**. Add one the way you add any other control in iOS, and choose which signal it starts.

**Shortcuts.** In the Shortcuts app, tap **+**, add the action **Start signal** from Semnal and choose a signal.

The iPhone must be unlocked for these to start. If it is locked, iOS asks for Face ID or your passcode first.

**Triggers.** In **Settings → Triggers** you can choose a signal for each of these:

- **Open app** starts the signal every time Semnal comes to the front, also when you come back from a phone call.
- **Shake** starts it after three hard shakes within a second. It works only while Semnal is open on the screen. A rough bus ride can set it off.
- **Phone moved** and **Charger unplugged** work with [Guard](#guard).

## 9. Guard {#guard}

Guard watches an iPhone that you have to leave alone. It starts a signal when someone moves the iPhone or unplugs it. Guard needs [Semnal Pro](#pro).

1. Tap **Guard** (the shield) at the bottom of the main screen.
2. Put the iPhone face down within 5 seconds.
3. To stop, draw your stop gesture or use Face ID.

{% include shot.html src="guard" alt="The Guard screen while it is guarding, with the face for the stop gesture." caption="Guard is watching. Leave this screen open." %}

- **The Guard screen must stay open.** With the iPhone locked or another app in front, nothing is watched.
- To watch the charger, plug it in before you start Guard. A power cut looks the same as someone pulling the cable.
- You choose the signal in **Settings → Triggers**, under **Phone moved** and **Charger unplugged**. If both are set to none, the Guard button is hidden.

## 10. Fake call {#fake-call}

Fake call shows a call screen, as if you were calling someone. Nobody is called.

1. Tap **Fake call** at the bottom of the main screen and hold the iPhone to your ear.
2. It rings for 5 seconds. Then a voice says your text, with a pause after each line so you can answer.
3. Tap **End** to close the call.

You set the name, the voice and the text in **Settings → Fake Call**. You can also choose a signal there that runs behind the call. It can record and tell your people.

- **End closes only the call.** The signal behind it runs on until you stop it.
- Only signals without sound or speech can run behind a call.
- Leaving the app ends the call.

## 11. Free and Pro {#pro}

| Free | Semnal Pro |
| --- | --- |
| Sound, light and recording on your iPhone | Push notifications to your people |
| SMS and Critical SMS | Recordings sent to your people |
| Receiving alarms from others | Guard |
| Fake call | |
| Tests, up to 20 a day | |

<div class="warn" markdown="1">

**Without Pro, a real alarm sends no push notifications and no recordings.** It uses SMS instead, so add numbers in **Settings → Alerts → SMS**. A test that reaches your people does not mean that a real alarm will.

</div>

**To get Pro,** open **Settings → Semnal Pro** and choose the monthly or the yearly plan. The App Store shows your price, and whether you get a free trial, before you buy.

{% include shot.html src="pro" alt="The Semnal Pro screen with the three things Pro adds." caption="The Semnal Pro screen." %}

**If you already pay** and Pro does not show, tap **Restore Purchases** at the bottom of that screen.

**To cancel,** use the iPhone's own **Settings → your name → Subscriptions**. Removing the app does not cancel it.

Prices, trials and refunds are in the [Terms](/terms).

## 12. A new iPhone and the account key {#new-iphone}

Semnal has no sign-up and no password. Your **account key** is your login. It brings your people back on a new iPhone.

Save it now, while you have your iPhone:

1. Open **Settings → Alerts → Push Notification → Account key**.
2. Copy the key into your password manager.

On the new iPhone, open the same screen, tap **I have a key** and type it in.

- If you use iCloud Keychain, the key can come to the new iPhone by itself.
- Your signals and settings come back through iCloud, if you use it. History and recordings stay on the old iPhone.
- **Anyone who has your key can receive the alarms sent to you.** Keep it like a password.

**Remove All Data,** in **Settings → Data**, deletes your account, your people, your History and your recordings. It cannot be undone, and it does not cancel Semnal Pro. The [Privacy Policy](/privacy) says what is kept, and for how long.

## 13. Problems and answers {#problems}

**Nobody was told.**
Look at the alarm screen. It says whether you have no connection, no people chosen or no Pro. Then check that the signal has **Push Notification** or **SMS** on.

**Someone does not get my alerts.**
In **Settings → Alerts → Push Notification**, look for "Alerts off on their phone". If it is not there, ask them to allow notifications for Semnal in iOS Settings and to check that their iPhone is not silenced. Then send a test.

**The test arrived without a sound.**
Tests are always silent. A real alarm has a sound, unless the iPhone is silenced.

**The SMS was not sent.**
You have to press **Send** in Messages. Critical SMS goes only when the iPhone is locked or you have left the app.

**The video stopped.**
The camera works only while Semnal is open on the screen. Sound keeps recording.

**The light went off.**
Locking the iPhone or leaving the app turns off the screen light, and can turn off the torch.

**I closed the app during an alarm.**
Open Semnal again. An alarm from the last 24 hours that was not stopped goes on.

**The QR code does not work.**
A code works once, for 10 minutes. Ask for a new one. Both of you need a display name and the internet.

**I forgot my stop gesture.**
Use Face ID or your passcode to stop the alarm. Then record a new gesture in **Settings → Alerts → Stop gesture**.

**Semnal cannot record, or does not know where I am.**
Open **Settings → Languages & Permissions**. It takes you to iOS Settings, where you can allow the camera, the microphone and location.

## 14. Contact {#contact}

Write to [contact@semnal.me](mailto:contact@semnal.me), or use **Settings → Report problem** in the app. I read these messages when I can. This is not an emergency line.
