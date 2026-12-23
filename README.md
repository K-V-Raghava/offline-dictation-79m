# Offline English dictation for Android

We built a voice keyboard for Android. You tap an orange button, speak English, and your words are typed into the app you are using. Your voice is turned into text on the phone itself, and the keyboard has no internet permission.

It uses SpeedASR, a small open program that turns speech into text. We added a second step that checks the text and fixes words that look wrong. These are real examples from our tests:

| SpeedASR wrote | After our check |
|---|---|
| Familiarity is a **filling** capable of degrees. | Familiarity is a **feeling** capable of degrees. |
| **Loves**, said the young man. | **Gloves**, said the young man. |
| Let the tiger eat the man, for men are **in** ungrateful race. | Let the tiger eat the man, for men are **an** ungrateful race. |

**Does it help?** Yes, but the gain was very different between our tests. When people read aloud, it removed about 1 in 10 mistakes on recordings we had never used before. In casual Indian English conversation, it removed fewer than 1 in 100.

**There is nothing to download here.** This page is a report on the project. The app and its code use parts made by other people, and we have not yet checked what we are allowed to share.

**On this page:** [Using it](#what-happens-when-you-tap-the-button) · [How it works](#how-it-works) · [Accuracy](#how-accurate-is-it) · [Phone results](#how-it-runs-on-a-phone) · [How we built it](#how-we-built-it) · [Weak spots](#where-it-still-struggles) · [Technical details](#technical-details) · [Credits](#credits)

## What happens when you tap the button

1. The orange button sits on top of your usual keyboard. You tap it, and a panel opens.
2. When the panel says "Listening", you talk. The first words show up in the panel after about one second.
3. When you stop, the app waits a moment to make sure you are finished. Then it types the text once and brings your usual keyboard back.
4. If you tap Cancel, the microphone stops and nothing is typed.

A few things to know about privacy:

- **The app you type into has its own rules.** Our keyboard cannot go online, but a chat app or a web page can save your text as soon as it appears.
- **The microphone only starts after a tap.** It also stops when the screen turns off.
- **Password boxes are blocked.** One exception is a password you have already made visible. Android does not always tell us that it is a password.
- **The button needs Android's accessibility permission.** It uses that to switch keyboards. It cannot read your screen or see what you type.
- **With Google's keyboard, wait for the orange button to appear.** It covers Google's own microphone. If you tap that spot too early, you can start Google's voice typing instead.

## How it works

Take the sentence "Familiarity is a filling capable of degrees." The words "filling" and "feeling" sound almost the same. If you only listen, it is easy to pick the wrong one. If you read the whole sentence, "feeling" makes more sense. Our check uses both the sound and the sentence.

**Step 1: Write a draft.** SpeedASR turns the sound into text. It also remembers other words that it almost chose.

**Step 2: Check the words around it.** A small language model called ELECTRA looks at the words before and after a doubtful word. It scores how well each choice fits. We combine that score with how well the word matches the sound. If another choice is clearly better, it replaces the word.

**Step 3: Go back to the sound.** Sometimes the right word was never on the list. So the system picks the words it is least sure about, up to about 20% of them. It checks those parts of the recording again and looks for words it missed.

**Step 4: Check the new choices.** They get the same kind of check, but only where step 2 changed nothing. If none is clearly better, the text stays as it is.

Most of the time, nothing changes. In our biggest test, the text stayed the same for 11,108 of the 12,768 recordings.

It can also be wrong. It once changed the correct sentence "Liter, roughly one quart" to "Leader, roughly one quart". For every recording it made worse, it improved about three.

### Why we kept it small

A model stores what it has learned as numbers, called parameters. We wanted to keep memory and battery use low, so we set a limit of 100 million for the speech model and the check together. We used 79.1 million.

## How accurate is it?

Every test recording comes with a written version of what was said. We compared our text with it and counted one mistake for each wrong, missing or extra word.

### The 30-hour test

This test has 12,768 recordings with 291,598 words. About 20 hours are people reading books aloud. About 10 hours are Indian English.

| | Mistakes | Mistakes per 100 words |
|---|---:|---:|
| SpeedASR alone | 13,681 | 4.69 |
| **SpeedASR with our check** | **13,015** | **4.46** |

That is 666 fewer mistakes, or about 1 in 20.

We had used these recordings in earlier experiments, so they were not new to us. We wanted to know if the check would also help on new recordings.

### The test on new speech

We set aside recordings that we never used to train the system or choose its settings. When everything was finished, we tested on them once.

| New recordings | Mistakes without the check | Mistakes with the check | Share removed |
|---|---:|---:|---:|
| 20 people reading aloud, 7.6 hours | 1,713 | 1,529 | **10.7%** |
| 27 people talking in Indian English, 6.1 hours | 16,368 | 16,234 | **0.8%** |

So the check helped much more with reading. In the conversations it removed just 134 of 16,368 mistakes. Those speakers came from only two groups, so this says little about how it works for everyone else.

### What these tests leave out

We ran both tests on a Mac, with the same model files and correction code that the phone uses. They do not include the part of the app that listens for pauses. Cutting speech at pauses costs some accuracy. In a separate test with 297 short conversation recordings, mistakes rose from 9.4 to 9.9 per 100 words when we split them at pauses.

## How it runs on a phone

We measured this on one fast Android phone with a Snapdragon 8 Elite Gen 5 chip. A slower phone will give different numbers.

| | SpeedASR alone | With our check |
|---|---:|---:|
| Time to process one minute of recorded speech | about 1.4 seconds | about 1.9 seconds |
| Extra battery use for one hour of dictation (estimate) | about 1.5% | about 2% |

- **Waiting time:** the final text was ready about 1.3 seconds after the speaker stopped.
- **Memory:** the highest we saw was 795 MB.
- **Storage:** about 362 MB after setup.
- **Battery:** we estimated this from the time the processor spent on dictation. Measuring it directly was not precise enough.

We also checked whether the phone writes the same text as the Mac. On 26 recordings, the words matched in 24. Two checks did not pass. In one noisy recording the phone wrote "Duntan" where the Mac wrote "Dunton". In a separate check, the phone split the speech at pauses, and one result differed from the Mac's by five words. Our limit was three.

**Why not a bigger model?** We tried Cohere Nano on the same phone. In an early test with 306 recordings it made 158 mistakes, and SpeedASR alone made 212. But for live dictation it needed more than three times the processor time. It added 1.12 watts to the phone's power use, and SpeedASR added 0.43. We wanted to keep that low, so we stayed with the small model.

## How we built it

### Where we started

An earlier version of this project removed 709 mistakes in the 30-hour test. But it used about 214 million parameters, more than twice our limit. The best earlier version under our limit removed 488.

### The test that rewarded losing a word

Early on, one new version seemed much better. It removed 556 mistakes. Then a review found that some of those points came from making the text worse.

Here is how. The correct text says "shoe boxes", and the draft says "shoeboxes". The test sees one wrong word and one missing word, so it counts two mistakes. Now change "shoeboxes" to "boxes". The test only sees that "shoe" is missing, so it counts one. The score got better, and the reader lost a word.

We had used the same scoring to train the system, so we had taught it to drop parts of words. It turned "southeast" into "east" and "marketplace" into "place".

When we put the missing parts back, the gain fell from 556 to 504. We changed the training so that dropping "shoe" earns nothing. We added a rule against cutting words apart, which catches most of these cuts but not all. From then on, we scored everything in two different ways.

### What helped

Two steps brought the gain. Choosing better between words that SpeedASR had already suggested removed 543 mistakes. Going back to the sound for new words removed another 134. Together that is 677.

This was measured with the full-size version. The version we made for the phone is smaller and works through long speech in pieces. In the same test it removed 666.

### What did not help

| What we tried | What happened |
|---|---|
| Training small extra parts inside SpeedASR with up to 45 hours of speech | It removed 26 of 2,559 mistakes. That is too few to know if it was luck |
| A model that listens to a word and judges if it matches the sound | Giving it the right recording or a wrong one made no clear difference to its choices |
| A better version of that model, trained on harder examples | This time the wrong recording did make it worse. But with the right one it got 4,873 of 5,141 choices right, exactly as many as our simpler method |
| Remembering more possible words in long recordings | One way of scoring liked it slightly more, the other slightly less |
| Searching the sound again for up to 70% of words | Three more mistakes removed on our practice recordings, for more than three times the searching |

### Making it work while you talk

SpeedASR expects a finished recording. If we simply cut the sound every 8 seconds, words near the cuts got lost, and mistakes rose from 446 to 656 in one test.

Now the system looks for a quiet moment after 20 seconds of speech, and cuts near 27 seconds if there is none. It also hears a little of the sound before and after each piece. With our check switched on, the phone version made 422 mistakes on the same test. Our full-size version, which heard each recording in one go, also made 422.

### Moving it to the phone

We rewrote the research code in C++ so it could run inside an Android app. Then we gave both programs the same settings and ran them on 1,627 recordings and 44 long ones. They produced the same text every time.

For the keyboard itself we compared 11 Android apps and chose Marmalade STT, which is open source. We built our models into it, removed its internet permission, and added the orange button.

### What the reviews found

Before we installed the new version, it went through two reviews. They found real problems. For example:

- The keyboard could stop after 28 seconds while you were still talking. Now it treats that point as a break between two pieces and keeps recording.
- On a web page, text could end up in the wrong box. Now the app holds the text and shows an Insert button when it is not sure.
- After you tapped Cancel, the microphone could stay on for a moment. Now it stops first.
- One of our own phone tests would have passed even if the check did nothing. We made it stricter.

### The button that disappeared

The keyboard worked, and later the orange button was gone. Our app had not crashed. The phone had closed it when it was swiped away from the list of recent apps. A setting called Autostart was off, so the phone did not start it again.

We turned Autostart on. We also made the button run separately from the speech part, so it can keep going if the speech part stops. Then we swiped the app away again. The phone closed the button, and it came back about a second later.

## Where it still struggles

- **Most mistakes are still there.**
- **It only understands English.**
- **Very short words can be missed.** A quick "no" may not count as speech. When we made the app more sensitive, it mistook twice as many breaths for words like "yeah".
- **A pause of about two seconds can end a dictation.** If you like to pause and think, choose "Tap to stop" in the settings.
- **We tested on one phone.**

## Technical details

<details>
<summary>Model sizes</summary>

| Part | Parameters |
|---|---:|
| SpeedASR v1, not retrained | 65,551,059 |
| ELECTRA small | 13,549,057 |
| First decision step | 11,339 |
| Second decision step | 5,179 |
| **Total** | **79,116,634** |

This total does not include two other models in the app. One detects speech, and the other decides when you are finished. The check also uses a 36 MB file with word frequencies and pronunciations.

The largest part of SpeedASR is stored with 8-bit numbers on the phone. That shrinks its file from 263 MB to 74 MB.

</details>

<details>
<summary>The 30-hour test in full</summary>

| Version | Mistakes | Word error rate |
|---|---:|---:|
| SpeedASR, full size, whole recordings | 13,636 | 4.6763% |
| SpeedASR, phone version | 13,681 | 4.6917% |
| Phone version with the check | 13,015 | 4.4633% |
| Full size with the check, whole recordings | 12,959 | 4.4441% |

- **By type of speech, phone version:** reading went from 6,631 to 6,136 mistakes. Indian English went from 7,050 to 6,879.
- **By recording:** the 890 recordings that improved had 977 fewer mistakes in all. The 296 that got worse had 311 more.
- **Uncertainty:** we resampled the speakers and conversations 5,000 times. In 95% of the draws, the check removed between 538 and 807 mistakes. Some groups have very few speakers, so this range says little about other people.
- **Second way of scoring:** the rules of a public speech leaderboard treat "shoeboxes" and "shoe boxes" as equal and ignore sounds like "um". By those rules, mistakes fell from 11,879 to 11,220.
- **Timing:** we removed the time limit for this test. The slowest correction took 0.51 seconds on the Mac. The app allows 1.5 seconds and types the draft if a correction takes longer.
- The recordings come from LibriSpeech, Monsoon, EdAcc and AppTek. We fixed the settings before the run and counted the result twice with separate code.

</details>

<details>
<summary>The test on new speech in full</summary>

| Recordings | Words | SpeedASR, full size | Phone version | Phone version with the check |
|---|---:|---:|---:|---:|
| LibriSpeech, 2,167 recordings | 75,489 | 1,703 | 1,713 | 1,529 |
| MD3, 11,016 pieces | 60,098 | 16,331 | 16,368 | 16,234 |

- **Reading:** the 95% range is 141 to 230 fewer mistakes, based on 20 readers.
- **Conversation:** the 27 speakers form only two connected groups, so we give no range. Mistakes fell by 96 in one group and by 38 in the other.
- **Second way of scoring:** 156 fewer in reading and 149 fewer in conversation.
- We left out 836 conversation pieces with no written text and 4 with no usable sound.

</details>

<details>
<summary>Phone measurements</summary>

| | SpeedASR alone | With the check |
|---|---:|---:|
| Seconds of speech processed per second | 42 to 44 | 31 |
| Processor time per second of live dictation | 0.12 s | 0.16 s |
| Pieces processed without a failure or timeout | 525 of 525 | 434 of 434 |

- We set the speech part to use one processor thread.
- First live words were ready after 0.86 to 0.87 seconds, final text 1.29 to 1.36 seconds after the end of speech. This comes from five runs with three recordings.
- Cohere Nano used 0.54 seconds of processor time per second of live dictation, and SpeedASR alone used 0.16 in that older test. The phone's power use rose by 1.12 watts with Cohere and 0.43 watts with SpeedASR.

</details>

## Credits

- [SpeedASR v1 65M](https://huggingface.co/SpeedAudio261119/SpeedASR-v1-65M), the speech model, Apache 2.0
- [ELECTRA small](https://huggingface.co/google/electra-small-discriminator) by Google
- [Marmalade STT](https://github.com/maxwhipw/marmalade-stt-android), the voice keyboard, Apache 2.0
- [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx), [ONNX Runtime](https://github.com/microsoft/onnxruntime), [kaldi-native-fbank](https://github.com/csukuangfj/kaldi-native-fbank), [KISS FFT](https://github.com/mborgerding/kissfft) and [RapidFuzz](https://github.com/rapidfuzz/RapidFuzz)
- Silero VAD, which detects speech, and Smart Turn, which decides when you are finished
- Word and pronunciation data from OpenSLR 11, WikiText-2 and the CMU Pronouncing Dictionary
- Test recordings from LibriSpeech, Monsoon, EdAcc, AppTek and MD3
- Training recordings from LibriSpeech, EdAcc and [Svarah](https://huggingface.co/datasets/ai4bharat/Svarah). One experiment also used Vaani

This is an independent project.
