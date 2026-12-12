# Drift · Focus Radio

**[Listen to Drift](https://drift-radio-studio.gleamingbee3.chatgpt.site/)**　·　[Open the studio](https://drift-radio-studio.gleamingbee3.chatgpt.site/?scene=mumbai&track=12&studio=1)　·　[Explore the soundtrack](https://drift-radio-studio.gleamingbee3.chatgpt.site/inside.html#catalogue)

[![An evening above Mumbai’s Marine Drive after the rain](https://drift-radio-studio.gleamingbee3.chatgpt.site/images/marine-drive.jpg)](https://drift-radio-studio.gleamingbee3.chatgpt.site/?scene=mumbai&track=12)

Drift is a browser radio for deep work. Start with rain over Mumbai’s Marine Drive, add a little vinyl crackle, then play a melody over the track. Share a link and someone else can hear the same mix.

**24 original tracks**　·　**49 min 07 sec**　·　**8 illustrated locations**　·　**8 ambient layers**

## Try it in a minute

1. Open [Monsoon Taxi](https://drift-radio-studio.gleamingbee3.chatgpt.site/?scene=mumbai&track=12&studio=1) and press **Play**. Follow the moving score or drag across the notes to jump to a beat.
2. Switch to **Play along**, choose **Record** and try the piano, pluck or bell. Select **Stop** and **Save MIDI** to keep your performance.
3. Try [Kyoto piano over Mumbai rain](https://drift-radio-studio.gleamingbee3.chatgpt.site/?scene=mumbai&track=3&mix=72.12.4.18.0.0.44.1.0&pin=1). Change the blend and use **Share** to create a QR postcard or a 30-second WAV.

## How it works

| Design question | Implementation |
| --- | --- |
| How can music and visuals stay in sync after seeking? | Python synthesizes the instruments and produces a score from the same performance. A server renders a four-bar image at a time. Canvas follows the audio clock. |
| How can one track feel different in another place? | Two playback channels crossfade songs. Web Audio mixes eight independently controlled loops, so a listener can keep a landscape and change its soundtrack. |
| What makes two songs at similar tempos feel different? | An [interactive chart](https://drift-radio-studio.gleamingbee3.chatgpt.site/inside.html#catalogue) compares BPM with notes per bar across 19,730 notes and drum hits. Selecting a song connects the data to a listening preview. |
| What happens when a tab goes to sleep? | The focus timer calculates elapsed rounds from saved deadlines. A local history view compares seven or 30 days and exports completed sessions to CSV. |

The interface works with touch and keyboard controls and respects reduced motion. Saved mixes, favourites and focus history stay in the listener’s browser. No sign-in is required.

**Built with** JavaScript, CSS, Web Audio, Canvas, Python, NumPy, SciPy, FFmpeg, Vite and Cloudflare Workers. The illustrations were created with AI image generation.

## About this showcase

This page showcases the live project. The application source, composition tools and original MIDI arrangements stay out of this repository. See [the project story](https://drift-radio-studio.gleamingbee3.chatgpt.site/inside.html) for the design and engineering decisions, or [credits and usage terms](https://drift-radio-studio.gleamingbee3.chatgpt.site/credits.txt) for more details.
