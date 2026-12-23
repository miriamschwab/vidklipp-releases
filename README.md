# VidKlipp

VidKlipp is a Mac app that turns a long video, like a podcast episode, webinar or talk, into short clips with captions, ready for Reels, Shorts, TikTok and LinkedIn. Clips can be vertical (1080 × 1920), portrait (1080 × 1350) or square (1080 × 1080). The work on your video happens on your own Mac: transcribing it, finding the speakers' faces, cutting the clips and adding the captions. The video itself isn't uploaded anywhere.

Get the latest version from [Releases](https://github.com/miriamschwab/vidklipp-releases/releases/latest).

## How it works

1. Add a video. Choose a video file on your Mac, or paste a link to a YouTube video you have the rights to. VidKlipp then transcribes it, which takes about five minutes for a 40-minute video.
2. Pick the clips. VidKlipp gives you a prompt and the transcript to copy into any AI chat, such as ChatGPT, Claude or Gemini. The chat asks a few questions about the video and suggests clips, and you paste its reply back into VidKlipp.
3. Review each clip. VidKlipp cuts, frames and captions every clip by itself, and removes the ums. You can trim the start or end, fix a misheard word, cut words or whole lines, add a piece from elsewhere in the video, or make the clip in another size.
4. Post them. Finished clips are saved as MP4 files, each with a captions file, in the folder you chose for that video.

Each project has its own settings: an intro, an outro, a logo in the corner, background music, caption colours, the usual clip length and size, and the names and terms the transcript should spell correctly. If you make clips for a series, save those settings as a preset and start the next project from it. Changing a preset only reaches older projects and clips when you apply it to them.

## Install

1. Download `VidKlipp-<version>.zip` from the [latest release](https://github.com/miriamschwab/vidklipp-releases/releases/latest) and open it.
2. Drag VidKlipp into your Applications folder.
3. Open VidKlipp. macOS shows a box saying "Apple could not verify 'VidKlipp' is free of malware", because this early version isn't signed with an Apple developer certificate yet. Click **Done**, not Move to Trash.
4. Open System Settings, go to **Privacy & Security**, and scroll down to the Security section. Next to "VidKlipp was blocked to protect your Mac", click **Open Anyway**, and confirm with your password or Touch ID.
5. Open VidKlipp again from Applications. If macOS asks once more, click **Open Anyway**. After that, VidKlipp opens normally.
6. On first launch, VidKlipp downloads the tools it needs (about 2 GB). Keep it open until that's done, which only happens once.

VidKlipp needs a Mac with Apple silicon (M1 or later).

When a new version comes out, a bar at the top of VidKlipp links to it. Quit VidKlipp, download the new zip, and drag the new copy into Applications. Until the app is signed, macOS may ask you to repeat steps 3 to 5 after an update. Your projects and presets stay as they are.

## Who made it

VidKlipp is made by [Miriam Schwab](https://miriamschwab.me). It's an early version, so if something doesn't work or you have an idea for it, send it through the [contact form on my site](https://miriamschwab.me/contact/).
