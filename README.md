**English** · [简体中文](README.zh-CN.md)　｜　[Get Rive on the App Store](https://apps.apple.com/us/app/rive-binaural-beats-brainwaves/id6502456407)

![Rive binaural beat example. The first 40 milliseconds of a 159 Hz tone on the left and a 154 Hz tone on the right, 5 Hz apart.](figures/binaural-5hz.png)

# Rive · A listening guide to binaural beats and nature sounds

Like the slow pulse under the rain, but find the hum a little too high? In Rive, drag the dot straight down. The pitch drops. The pulse stays put.

Rive is an iPhone app for mixing binaural beats or isochronic tones with rain, streams and other sounds. We built it for the quiet stretches of a day, whether you’re reading, meditating or settling in for the night. Here’s how to find a mix you want to keep listening to.

[Pitch and beat](#why-does-a-5-hz-beat-show-up-at-159-hz) · [Programs and timers](#does-a-15-minute-timer-fit-a-30-minute-program-into-half-the-time) · [Nature sounds](#what-we-listen-for-in-rain-streams-and-thunder) · [Audio measurements](#do-the-tones-survive-aac-compression) · [Research](#what-does-the-research-tell-us)

## Try the same 4 Hz beat at two pitches

1. Put on stereo headphones at a comfortable low volume. Pick **4Hz · Steady Beat**, choose **Binaural** and center the dot on the tuning panel.
2. Listen for a few seconds. Drag the dot straight down, halfway from the center to the bottom. Listen to the pitch of the hum.
3. Keep the pitch you prefer and add rain. Wait for a lull, then move the dot sideways. Left brings out the rain. Right brings out the tones.

| Dot position | Left ear | Right ear | Beat |
| --- | ---: | ---: | ---: |
| Center | 122 Hz | 118 Hz | 4 Hz |
| Halfway down from center | ~92 Hz | ~88 Hz | 4 Hz |

**Why wait for a lull?** A hum you can barely hear in a downpour can take over when the rain lets up. Put the phone down for a few minutes. If you catch yourself counting pulses when you’d rather drift off, move the dot a little to the left.

## Why does a 5 Hz beat show up at 159 Hz?

Look at the two waves at the top of this page. Rive generates a separate sine tone for each ear in real time. Start with a center frequency of 156.5 Hz. Add 2.5 Hz on the left and subtract 2.5 Hz on the right. You get **159 Hz on the left and 154 Hz on the right**. A spectrum analyzer looking at the left channel will show a peak at 159 Hz.

With one tone in each ear, you may hear a pulse five times a second. **5 Hz describes the difference between the tones.** That number alone tells us nothing about your brain’s electrical activity.

The opening illustration uses an example pair. In Rive’s **5Hz · Steady Beat** program, the centered setting uses 120 Hz as its midpoint. The two tones are 122.5 and 117.5 Hz. The hum changes pitch, but the two ears are still 5 Hz apart.

### What happens if you take one earbud out?

Turn off the music and ambient sounds first. If your earbuds pause automatically, mute one channel instead.

| Mode | What each ear receives | With one channel muted |
| --- | --- | --- |
| Binaural | A steady tone, slightly higher on one side | One steady tone remains |
| Isochronic | A tone that pulses in volume at the same rate on both sides | The pulse remains |

Still hearing a pulse on one side in binaural mode? Check **Mono Audio** on your phone. When both tones reach one ear, their physical interference can produce an [audible monaural beat](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0286023). If you prefer a speaker, try the isochronic setting.

## Does a 15-minute timer fit a 30-minute program into half the time?

**Morning Meditation** plays 10 Hz, 5 Hz and 20 Hz for ten minutes each. With a 15-minute timer, you’ll hear ten minutes at 10 Hz and five at 5 Hz. You’ll miss the 20 Hz ending. **The timer sets the stopping point.** Each stage keeps its length, and the program cycles back to the beginning if there’s time left.

### Why nothing happens at minute 30 in our rain video

For a 45-minute bedtime video, we used the five stages of Rive’s **Nighttime Rest** program. Learn the sound of each transition and you can start working out how long you’ve been awake. That’s why we listened closely to the joins.

| Time | Beat | Left / right | What we did in the video |
| --- | ---: | --- | --- |
| 00:00–10:00 | 4 Hz | 122 / 118 Hz | Start the rain and tones together |
| 10:00–20:00 | 2 Hz | 121 / 119 Hz | Change tones, keep the rain going |
| 20:00–30:00 | 1 Hz | 120.5 / 119.5 Hz | Change tones, keep the rain going |
| 30:00–40:00 | 1 Hz | 120.5 / 119.5 Hz | Let both tones run straight through |
| 40:00–45:00 | 2 Hz | 121 / 119 Hz | Change tones, keep the rain going |

At each pitch change we faded the old pair out over 15 milliseconds and the new pair in over the next 15 to avoid a click. At 30 minutes the tones stayed the same, so we kept their phase continuous. Even a brief dip in level could have given the time away.

We kept the tones at the same level as in our two videos without rain and turned the music down by about 3 dB. Those are production choices for this mix. The stages describe the audio. They can’t tell us which stage of sleep a listener is in.

## What we listen for in rain, streams and thunder

**“It sounds like frying bacon.”** That was some of the most useful feedback we got on our drizzle. We removed the sharp taps of drops hitting a roof and rolled off some high frequencies. Changing both at once left us wondering which mattered more. Now we compare rain textures at matched loudness first, then put the level differences back to see how the slider feels.

**We turned the drizzle down twice.** The light rain recording was already quiet. The slider turned it down again. We narrowed the gap between 10% and 100% rain intensity from about 34 dB to 12 dB, blending between five rain textures. Try setting a comfortable volume for the downpour, then slide back to drizzle. How much detail can you still hear?

**The splash you learn to expect.** Around 15% stream intensity, you can pick out individual bubbles. Around 75%, they give way to a broad rush of water. Even a seamless loop can give itself away if one distinctive splash keeps coming back.

For the river we use 110 seconds of [River Flow 1 by deadrobotmusic](https://freesound.org/people/deadrobotmusic/sounds/591733/). We pick stretches of 10 to 14 seconds and crossfade for 2.5 seconds. We also keep consecutive start points at least two seconds apart. In two simulations of 100,000 transitions using the same random seed, adding that rule cut the share of adjacent pairs reusing at least five seconds of audio from 13.7% to 9.5%. How often listeners recognize a splash is still an open question.

**Why does quiet thunder still sound close?** A sharp clap can feel close even at low volume. For distant thunder we stretch the onset from about a quarter of a second to about a second, soften the highs and let the tail linger. Keep the rain steady and change only the distance. Listen for the way the first rumble builds.

## Do the tones survive AAC compression?

We decoded three finished videos to check. Here are eight seconds of the rain mix, from 24:56 to 25:04, where the tones are just 1 Hz apart.

![Measured spectrum at 25 minutes. The orange right channel peaks at 119.5 Hz. The green left channel peaks at 120.5 Hz.](figures/rain-at-25-min.png)

*Frequency runs across the horizontal axis. Both channels share a 0 dB reference, the highest peak between 110 and 136 Hz in this excerpt.*

At 120.5 Hz the left channel was 48.7 dB stronger. At 119.5 Hz the right was 53.3 dB stronger. We took eight seconds around the midpoint of every stage in the three videos, decoded the stereo audio at 48 kHz and applied a Hann window to each channel before measuring the spectrum. **The strongest peaks in the 110–136 Hz band matched the intended pair in all 13 excerpts.**

Why hesitate to call that 53.3 dB of channel separation? Across five consecutive eight-second windows starting at 24:40, the right channel’s lead at 119.5 Hz ranged from 39.7 to 53.3 dB. Rain contributes energy there too. We can verify the peak locations in those exports. We can’t isolate codec crosstalk from the mix or say what happens when a video platform encodes it again.

## What does the research tell us?

In a [randomized trial of preoperative anxiety](https://pubmed.ncbi.nlm.nih.gov/16115248/), two groups heard the same soundtrack, one with binaural beats added. For that comparison, both the listener and the investigator were blind to which version was playing. Anxiety scores fell by an average of 26.3% with the beats and 11.1% with the soundtrack alone (p = 0.001). The study didn’t test Rive or measure time to fall asleep. A group average can’t predict an individual response.

Does electrical activity in the brain follow the beat? A [2023 systematic review](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0286023) found five studies consistent with that hypothesis, eight with contradictory results and one with mixed results. When we read an EEG graph, we start with two questions.

- **Were the listeners’ eyes closed both times?** A [resting EEG study](https://pubmed.ncbi.nlm.nih.gov/17911042/) found higher average alpha power with eyes closed. Closing your eyes as you press play makes it hard to separate the two effects.
- **Does the vertical axis show power or a percentage?** Say theta power stays at 2 units while total power drops from 10 to 8. Theta’s share rises from 20% to 25% even though its absolute power hasn’t changed.

For a first listen, we’d start with a question you can answer without a lab. **At the same 4 Hz beat, do you still like the pitch you picked once you’ve listened for ten minutes?**

[Try Rive on iPhone](https://apps.apple.com/us/app/rive-binaural-beats-brainwaves/id6502456407)　·　[简体中文版](README.zh-CN.md)
