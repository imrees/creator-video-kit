# Creator Video Kit (beta)

Creative videos, for every creator.

A free plugin for Claude on your Mac. Give it a web page, a clip of you talking, or your screen. Claude storyboards, edits and checks the video, uploads it to your own YouTube channel after your yes, and puts the link on your clipboard.

**Download the latest version:** [creator-video-kit.zip](https://github.com/imrees/creator-video-kit/raw/main/creator-video-kit.zip) (0.1.0-beta.9, [release notes](RELEASE-NOTES.md))

Examples: [Creative kit examples on YouTube](https://www.youtube.com/playlist?list=PLSBVqsLeE5kI) · About the kit: [reesgargi.com/kit](https://reesgargi.com/kit)

## What it does

- **What should I record?** Claude reads the work you did with it, finds the video in it, plans it and writes the talking points in your voice. Say "I'm here" and it records.
- **Make website video.** Give Claude a link. It works out who the video is for, writes five scenes, takes sharp pictures of the page and builds the video with a moving camera and a pointer. You approve a storyboard made of real frames before it renders.
- **Make my camera video.** Hand over a clip of you talking. Claude cuts it, times captions to your words, and adds cards, counters, memes and a closing card, as a vertical short or a YouTube video.
- **Record my app.** Say "Let's record". OpenScreen records your screen, with or without your camera; Claude cuts the pauses, zooms on the clicks and adds captions. When you are on camera, the video is built around you: your face full screen while you talk, the screen beside you while you show something, a zoom on what you type so it reads on a phone, a slow documentary camera for the lines that matter, chapters, key lines, graphics and music. A second camera (your phone) is lined up by sound.
- **Share with team.** After your yes, the video goes to your YouTube channel as Unlisted or Private, and the link lands on your clipboard. Cmd+U does the same for any video in Finder, even when Claude is closed.
- **Ears.** Claude cannot hear your video. Ears can: a second listener that catches a clipped word, a cough, or music over your voice before you publish. Optional, with the pass from your welcome email.

## What you need

- A Mac with Apple silicon (M1 or newer).
- The Claude desktop app. The Free plan works in a chat; Claude Code needs a paid plan and is much faster.
- [OpenScreen](https://getopenscreen.com), free and open source, for screen takes.
- Node.js and Remotion for the video work. Claude checks and offers to install them. Remotion's licence is yours to hold: free for individuals and small teams.
- A YouTube channel.
- Optional: your own ElevenLabs account for a voice and music, your own stock library (Envato or another you connect to Claude) for stock footage.

## Set up

1. Download `creator-video-kit.zip` above.
2. In Claude, open Customize, then Plugins, choose Add, then Upload plugin, and pick the zip.
3. Install OpenScreen in Applications, open it once to allow screen recording, camera and microphone, then quit it. Claude starts it by itself.
4. In Claude Code (fastest) or a chat, say **What should I record?**, **Make a video of my homepage** with the link, **Make this camera video awesome** with a clip of you talking, or **Let's record**.
5. Optional: when Claude asks for your Ears pass, give it the code from your welcome email.

## Connecting YouTube

The kit signs in to YouTube in one of two ways:

- **The invited beta.** You sign in through the kit's own Google project. Google allows a project in testing only a limited number of people, added by hand, so your Gmail has to be on the list first: [ask for a place](https://reesgargi.com/kit). Until then, sign-in stops with a Google error. During the beta, Google asks you to sign in again every 7 days.
- **Your own Google project.** Coming soon: bring your own Google Cloud project and connect without an invite.

Nothing goes up without your yes, and nothing is ever made Public without a second yes.

## Privacy

The kit runs on your Mac. Your videos go from your Mac straight to YouTube.

One thing can leave your Mac for our server, and only if you switch it on: **Ears.** When you have a pass and have said yes, the sound of a finished video (never the picture) goes to our server, which passes it to Google AI (Gemini) and returns what it heard. We keep no sound; we count your listens (ten a day). Without a pass, nothing from the kit comes to us. The full privacy note: [reesgargi.com/terms#kit](https://reesgargi.com/terms#kit).

## Feedback

Something broke, or you made something good with it? Write to iam@reesgargi.com.

Made by [Rees Gargi](https://reesgargi.com).
