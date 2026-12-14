# The Final Video: How to Record and Upload It

*Türkçesi: [`VIDEO_TR.md`](VIDEO_TR.md)*

**Due: Wednesday 16 Dec, 23:59** (both sections)

The final video is your defence. The video must be at most 5 minutes long. If 5 minutes is not enough for you,
open an issue before you record, mention @VedatCOSKUN, and ask for more time with your reason. You must record
the video in one take, without cuts.

The video is recorded with the last version that you submitted to your store. If your app is not live yet,
install it from your store's test track.

You will record the video with Zoom. Zoom records to your computer, also with a free account. Your phone's screen
and your face appear in the same recording.

## A. Set-up (once, about 10 minutes)

1. Install the Zoom app on your computer and sign in with a free Zoom account.
2. On zoom.us, open Settings → Recording and turn on these three settings: **Local recording**, **Record video
   during screen sharing** and **Place video next to the shared screen in the recording**.
3. Install the Zoom app on your phone. You do not need to sign in on your phone. If you use a Mac and an iPhone,
   you do not need this step either; see the cable option in part B.
4. On your computer, give Zoom access to the camera and the microphone. On a Mac, you must also give Zoom the
   **Screen Recording** permission.
5. **Set the course background in Zoom on your computer. A video without this background will not be accepted.**
   Open `week11/zoom_background.pptx` in PowerPoint, Keynote or Google Slides. Change only the four white texts:
   `FirstName` (your first name), `LASTNAME` (your last name in capital letters), `CleverApp` (the name of your app)
   and `App Store` (your store). Then save the slide as a PNG image (PowerPoint on a Mac: File → Export → PNG;
   on Windows: File → Save As → PNG → Just This One; Google Slides: File → Download → PNG; Keynote: File → Export
   To → Images). You may instead change `week11/zoom_background.png` with an AI tool, but check every letter. In
   Zoom, open **Settings → Background & Effects → Virtual Backgrounds**, click **+ → Add Image** and choose your
   image. Sit between the two dashed lines. Your computer's camera must stay on during the whole recording.
6. Turn on "Do Not Disturb" on your phone. Your phone's battery must be full. Delete your app from your phone; you
   will install it again in the video.
7. **Before the real recording, take a 20-second trial recording and watch it.** If your voice, your phone's
   screen, your face or the background is missing, or the text of the background is reversed, fix the settings.
   You do not upload this recording.

## B. Recording (step by step)

1. Record in a quiet room. The light must be in front of you, not behind you.
2. On your computer, start the meeting with **New Meeting**. Your camera and your microphone must be on.
3. On your phone, open Zoom, tap **Join** and enter the meeting ID. Change your name on the phone to "Screen". Turn
   off the phone's microphone, camera and sound, so that there is no echo.
4. On your computer, click **Record → Record on this Computer**.
5. Look at the camera and say the opening sentences (about 20 seconds):
   > "My name is ‹First Last›, and my student number is ‹number›. I am a ‹Software / Computer› Engineering student
   > at Istanbul Atlas University. This is my final video for the course AI-Assisted Software Development. My app
   > is ‹App name›."
6. On your phone, tap **Share → Screen → Start Broadcast** (on Android, **Start now**). In the recording, your
   phone's screen will be large and your face will be small next to it.
7. On your phone, show these in order, and say in one sentence what you do at each step:
   1. the store page or the test track page of your app, with the version number,
   2. your app being installed and opened from the home screen,
   3. the login with **Demo**,
   4. every `must` requirement: first say its number and name, for example "REQ-002, creating a course", then run
      it in the app,
   5. the account deletion button and the chatbot's report button (if your app has them; ASSIGNMENT_11 §4.2),
   6. one thing in your app that does not work or is limited.
8. Say the closing sentence:
   > "This is the final video of ‹App name›."
9. Tap **Stop Share** on your phone, click **Stop Recording** on your computer, then click **End Meeting**.
10. Zoom will convert the recording to an .mp4 file. Wait until it finishes. The file will be saved in the
    Documents/Zoom folder.
11. Watch the whole video. Check that your face is visible, that the phone's screen can be read, and that your voice
    can be heard.

**Option: if you use a Mac and an iPhone, you can share your phone with a cable.** Your phone then does not need to
join the meeting.

- Skip step 3.
- In step 6, choose **Share Screen → iPhone/iPad via Cable** in Zoom on your computer, and connect your iPhone to
  your Mac with a cable.
- If the iPhone asks "Trust This Computer?", tap **Trust**.
- The other steps stay the same.

## C. Upload

1. Upload the video to YouTube. Set the visibility to **Unlisted** and choose "No, it's not made for kids".
2. Write the title as `AIASD – ‹App name›`. Your student number must not be in the title.
3. Open the link in a private (incognito) browser window and check that the video plays.
4. Write the link in the `final_url` field of `week11/video.json`.
5. Save two screenshots of the version in the video in `week11/`: the version number in your store's console
   (`version_console.png`) and the same number inside the app (`version_app.png`).
6. You must commit and push from the terminal of your own computer.

## D. Be careful

- A video without sound will not be counted. You may wear headphones.
- For privacy, other people's e-mail addresses must not appear on the screen. A password, a key and the code of the
  review account must not appear either. For this reason, you must log in with the Demo button.
- You must hold your phone upright, and notifications must be off.
- The video must be recorded in the language of your class: English for the EN section, Turkish for the TR section.

---

© 2026 Prof. Dr. Vedat COŞKUN. All rights reserved. This document is course material of AIASD (Istanbul Atlas
University, Fall 2026), given to the enrolled students for use in the course only. It may not be copied, shared or
published without written permission. You may give it to your AI assistant for your work in this course. This notice
covers this document, not the work that you make.
