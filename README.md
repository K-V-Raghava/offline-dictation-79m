# Offline English dictation for Android

We built a voice keyboard for Android. You tap an orange button, speak English, and your words are typed into the app you are using. The phone does all the work itself. The keyboard has no internet permission, so it cannot send your voice anywhere.

It starts with SpeedASR, a small open speech model. We added a second step that checks the text and fixes words that look wrong. These are real examples from our tests:

| SpeedASR wrote | After our check |
|---|---|
| Familiarity is a **filling** capable of degrees. | Familiarity is a **feeling** capable of degrees. |
| **Loves**, said the young man. | **Gloves**, said the young man. |
| Let the tiger eat the man, for men are **in** ungrateful race. | Let the tiger eat the man, for men are **an** ungrateful race. |

**Does it help?** Yes, but how much depends on how you speak. When people read aloud, it removed about 1 in 10 mistakes on recordings we had never used before. In casual Indian English conversation, it removed fewer than 1 in 100.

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

## How it works

Take the sentence "Familiarity is a filling capable of degrees." The words "filling" and "feeling" sound almost the same. If you only listen, it is easy to pick the wrong one. If you read the whole sentence, "feeling" makes more sense. Our check uses both the sound and the sentence.

**Step 1: Write a draft.** SpeedASR turns the sound into text. It also remembers other words that it almost chose.

**Step 2: Read the whole sentence.** A small language model called ELECTRA looks at the words before and after each doubtful word. It scores how well each choice fits. We combine that score with how well the word matches the sound.

**Step 3: Go back to the sound.** Sometimes the right word was never on the list. So the system picks the words it is least sure about, up to about 20% of them. It searches the sound at those moments again and looks for new choices.

**Step 4: Decide.** The new choices get the same kind of check. If one is clearly better, it replaces the word. If not, the draft stays.

Most of the time, nothing changes. In our biggest test, the check left 11,108 of 12,768 recordings exactly as they were.

It can also be wrong. It once changed the correct sentence "Liter, roughly one quart" to "Leader, roughly one quart". For every recording it made worse, it improved about three.

### Why we kept it small

A model stores what it has learned as numbers, called parameters. More parameters usually mean more memory and more battery use. We set a limit of 100 million for the speech model and the check together. We used 79.1 million.

## How accurate is it?

We played recordings to the system and compared its text with a correct written copy. A wrong word, a missing word, or an extra word each count as one mistake.

### The 30-hour test

This test has 12,768 recordings with 291,598 words. About 20 hours are people reading books aloud. About 10 hours are Indian English.

| | Mistakes | Mistakes per 100 words |
|---|---:|---:|
| SpeedASR alone | 13,681 | 4.69 |
| **SpeedASR with our check** | **13,015** | **4.46** |

That is 666 fewer mistakes, or about 1 in 20.

We had used these recordings in earlier experiments, so they were not new to us. We needed a second test to know if the improvement was real.

### The test on new speech

At the start of the project we put some recordings aside and did not touch them. When everything was finished, we tested on them once.

| New recordings | Mistakes without the check | Mistakes with the check | Removed |
|---|---:|---:|---:|
| 20 people reading aloud, 7.6 hours | 1,713 | 1,529 | **10.7%** |
| 27 people talking in Indian English, 6.1 hours | 16,368 | 16,234 | **0.8%** |

So the check works well on clear speech. In casual conversation it hardly makes a difference. SpeedASR itself struggles there, with about 27 mistakes per 100 words, and our check cannot repair a draft that is that far off.

### What these tests leave out

We ran both tests on a Mac, with the same model files and correction code that the phone uses. They do not include the part of the app that listens for pauses. Cutting speech at pauses costs some accuracy. In a separate test with 297 short conversation recordings, it raised the mistakes from 9.4 to 9.9 per 100 words.

## How it runs on a phone

We measured this on one fast Android phone with a Snapdragon 8 Elite Gen 5 chip. A slower phone will give different numbers.

| | SpeedASR alone | With our check |
|---|---:|---:|
| Time to process one minute of speech | about 1.4 seconds | about 1.9 seconds |
| Battery used by one hour of dictation (estimate) | about 1.5% | about 2% |

- **Waiting time:** the final text was ready about 1.3 seconds after the speaker stopped. Most of that is the app making sure you are finished.
- **Memory:** the highest we saw was 795 MB.
- **Storage:** about 362 MB after setup.
- **Battery:** we worked this out from how hard the processor was busy. Measuring it directly was not precise enough.

We also checked whether the phone writes the same text as the Mac. On 26 recordings, the words matched in 24. Two checks did not pass. In one noisy recording the phone wrote "Duntan" where the Mac wrote "Dunton". In another, cutting the speech at pauses changed five words, and our limit was three.

**Why not a bigger model?** We tried Cohere Nano on the same phone. In an early test with 306 recordings it made 158 mistakes, and SpeedASR alone made 212. But for live dictation it needed more than three times the processor time and over twice the power. We wanted something you can use all day, so we stayed with the small model.

## How we built it

### Where we started

An earlier version of this project removed 709 mistakes in the 30-hour test. But it used about 214 million parameters, more than twice our limit. The best small version we could compare with removed 488.

### The test that rewarded losing a word

Early on, one new version seemed much better. It removed 556 mistakes. Then a review found that some of those points came from making the text worse.

Here is how. The correct text says "shoe boxes", and the draft says "shoeboxes". The test sees one wrong word and one missing word, so it counts two mistakes. Now change "shoeboxes" to "boxes". The test only sees that "shoe" is missing, so it counts one. The score got better, and the reader lost a word.

We had also used this scoring to teach the system which changes were good. So it learned to do this. It turned "southeast" into "east" and "marketplace" into "place".

When we undid those cuts, the 556 dropped to 504. We then fixed the training, added a rule against cutting words apart, and scored everything in two different ways from that point on. The new rule catches most of these cuts, but not all of them.

### What helped

Choosing better between words that SpeedASR had already suggested removed 543 mistakes. Going back to the sound for new words removed another 134. Together that is 677. The phone version removes 666.

### What did not help

| What we tried | What happened |
|---|---|
| Training small extra parts inside SpeedASR with up to 45 hours of speech | It removed 26 of 2,559 mistakes. That is too few to know if it was luck |
| A model that listens to a word and judges if it matches the sound | It chose about as well when we gave it the wrong recording, so it was not really listening |
| A better version of that model, trained on harder examples | This one did listen. But it got 4,873 of 5,141 choices right, exactly as many as our simpler method |
| Remembering more possible words in long recordings | About the same result, with more work |
| Searching the sound again for up to 70% of words | Slightly better, for more than three times the searching |

### Making it work while you talk

SpeedASR expects a finished recording. A person dictating is still talking. If we simply cut the sound every 8 seconds, words near the cuts got lost, and mistakes rose from 446 to 656 in one test.

Now the system waits for a quiet moment before it cuts. It also hears a little of the sound before and after each piece. With that, and with our check, the phone version made 422 mistakes on the same test. That is as good as our full-size version did when it heard each recording in one go.

### Moving it to the phone

We rewrote the research code in C++, a language that runs fast on phones. Then we ran both versions with the same settings on 1,627 recordings and 44 long ones. The text was the same every time.

For the keyboard itself we compared 11 Android apps and chose Marmalade STT, which is open source. We built our models into it, removed its internet permission, and added the orange button.

### What the reviews found

Before we installed the new version, it went through two reviews. They found real problems, and we fixed the ones that mattered in daily use. For example:

- The keyboard could stop after 28 seconds while you were still talking. Now it keeps going until you finish.
- On a web page, text could end up in the wrong box. Now the app holds the text and shows an Insert button when it is not sure.
- After you tapped Cancel, the microphone could stay on for a moment. Now it stops first.
- One of our own phone tests would have passed even if the check did nothing. We made it stricter.

### The button that disappeared

The keyboard worked, and later the orange button was gone. Our app had not crashed. The phone had closed it when it was swiped away from the list of recent apps, and a setting called Autostart was off, so it never came back.

We turned Autostart on. We also moved the button into its own small part of the app, so a problem in the speech part cannot take it down. When the app is swiped away now, the phone still closes the button, but it returns after about a second.

## Where it still struggles

- **Most mistakes are still there.** The check removes some of them, not all.
- **Casual conversation** barely improves.
- **It only understands English.**
- **Very short words can be missed.** A quick "no" may not count as speech. When we made the app more sensitive, it started typing breaths as "Yeah".
- **A pause of about two seconds can end a dictation.** You can change this in the settings.
- **We tested on one phone.**

## Technical details

<details>
<summary>Model sizes</summary>

| Part | Parameters |
|---|---:|
| SpeedASR v1, unchanged | 65,551,059 |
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
- **By recording:** the count went down in 890 recordings by 977 in total, and up in 296 recordings by 311 in total.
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

- The speech part runs on one processor core.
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
