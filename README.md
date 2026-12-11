# Tiffin for Mac

Tiffin records your meetings and writes the notes, on your Mac. This is an early build.

**[Download Tiffin](https://github.com/siddharthjc/tiffin-releases/releases/latest/download/Tiffin.dmg)**

## You need

- A Mac with Apple silicon (M1 or later). Intel Macs can't run it.
- macOS 26 or later.
- Apple Intelligence turned on, for summaries and titles.

## Install

1. Open `Tiffin.dmg` and drag **Tiffin** onto the **Applications** folder.
2. Open Tiffin from Applications and click **Open** when macOS asks.
3. When you first record, allow the microphone and **System Audio Recording** when macOS asks. The first recording may also download Apple's speech model, so be online for it.

## Updates

Tiffin asks whether it may check for updates automatically. You can also choose **Tiffin > Check for Updates…**, or change this in **Settings > General**.

## Calendar, chat and dictation

- Home can show your calendar once you allow it, and names notes after the meeting you're in.
- **Ask Tiffin**, in the sidebar, answers questions about your meetings.
- To dictate into any app, turn on **Settings > Dictation**, then hold **fn** and speak. macOS asks for Accessibility access.

## Calls and headphones

Tiffin records your microphone and what your Mac plays, so the other people on a call are in your notes, even when you wear earphones. Music, videos and alerts playing at the time are recorded too. To record only your microphone, turn off **Settings > General > Record call audio**.

If others are missing from a note, open **System Settings > Privacy & Security > Screen & System Audio Recording**, allow Tiffin under **System Audio Recording Only**, then record again.

Tested with wired earphones. Not yet tested with Bluetooth headphones or on speakers, where voices may come through doubled. Use headphones if you can.

## Better transcripts (optional)

Tiffin starts with Apple's speech models. It can also use these, under **Settings > Transcription**:

- **Hindi or Hinglish:** Shruti (30 MB), or the optional IndicConformer (138 MB). Make sure your choice is selected under **Use for final transcripts**.
- **English:** Parakeet (464 MB), with **Meeting language** set to English.
- **Multiple speakers:** Voice separation (14 MB), to label speakers and attribute action items.

Shruti and Parakeet download automatically in the background.

## Your data

Your meetings and recordings stay on your Mac. Tiffin goes online only to download speech models and to check for updates. The one exception is off until you turn it on: **Settings > Privacy** can let an AI assistant read your meetings, and what it reads goes wherever that assistant runs.

This early build has had little testing with real meetings. Don't rely on it for anything you can't afford to lose.

**Tell people you're recording them.**

## About this repository

It holds Tiffin's downloads and update feed. It doesn't contain the app's source code, so the "Source code" archives GitHub adds to each release include only this page.

## Credits

- Parakeet TDT 0.6B v2 by NVIDIA, Core ML conversion by FluidInference, CC BY 4.0.
- Voice separation: pyannote.audio (MIT) and WeSpeaker (CC BY 4.0), Core ML conversion by FluidInference.
- Shruti by Udgam Labs.
- IndicConformer by AI4Bharat (MIT), ONNX conversion by OpenVoiceOS. ONNX Runtime by Microsoft (MIT).
- Updates by [Sparkle](https://sparkle-project.org).

Software licences are in the `Licences` folder inside the download.
