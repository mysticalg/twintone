# TwinTone

[Open TwinTone in your browser](https://mysticalg.github.io/twintone/)

A pitch matcher for comparing a single tone with two equally spaced tones either side of it. No installation, microphone or sign-in required.

![TwinTone showing a centre pitch of 8,000 Hz](preview.png)

## How to listen

1. Turn down your device first. Keep the sound barely audible. Never raise the volume to find a high frequency you cannot hear.
2. Press **Tune in**. Drag the pitch slider, type a frequency in the centre display, or use the plus and minus buttons with a step as small as 1 Hz.
3. Set **Spacing**. For example, 8,000 Hz with ±250 Hz gives 7,750 Hz and 8,250 Hz.
4. Press **Activate pair** to replace the centre tone with both nearby tones on the selected output. Press **Stop** or Escape to end playback. Tuning has no timer. The pair stops automatically after 15 seconds. Leaving the window stops either mode.

**Output** defaults to Both. Choose Left or Right to send the entire signal to just one stereo channel. Switching during playback preserves the pitch, volume setting and pair timer. Mono settings can mix channels. Room reflections still affect the sound, and either speaker can reach both ears. This is not a hearing test.

The 500–18,000 Hz range is a software setting. Actual output and loudness depend on your hardware. Stop if the sound is uncomfortable or the ringing gets worse.

## Hearing advice

This experiment has no proven ability to cancel or cure tinnitus. The spacing and timer are interface defaults, not treatment recommendations. See [NICE guidance](https://www.nice.org.uk/guidance/ng155) and [NHS tinnitus advice](https://www.nhs.uk/conditions/tinnitus/).

Seek emergency care for tinnitus after a head injury or with sudden hearing loss, facial weakness or vertigo. Seek urgent medical advice for ringing in time with your pulse. Arrange a hearing assessment for persistent or troublesome symptoms.

## Running locally

Download this repository and open index.html in a modern browser. Web Audio generates the tones on your device. The app saves only pitch and spacing in browser storage when available. It includes no analytics and sends no pitch settings to a server.
