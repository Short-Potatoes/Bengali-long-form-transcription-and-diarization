# Who Said What, in Bengali

![Illustration of the output: Bengali sentences with a time and a speaker next to each one](docs/cover.jpg)

Turns hour-long Bengali recordings into text, and marks who is speaking and when.

We built it for two DL Sprint 4.0 contests on Kaggle and wrote it up in a paper: [An Investigation Into Various Approaches For Bengali Long-Form Speech Transcription and Bengali Speaker Diarization](https://arxiv.org/abs/2603.03158).

## The problem

Turning a short, clean sentence into text is easy today. An hour of real Bengali talk is much harder:

- the speech model (Whisper) can only listen to 30 seconds at a time
- there is music and noise behind the voices
- several people speak, sometimes at once, and nobody says how many there are
- there is far less Bengali training data than English

## The solution

Two pipelines that share one model we trained ourselves, which finds where speech starts and stops.

**What was said:** find the speech → cut it into short pieces → write each piece down with a Whisper model trained on Bengali → remove words the model repeats by mistake.

**Who said it:** remove the background noise → count the speakers → run again with that number fixed → remove tiny pieces that are probably mistakes.

## The thinking behind it

- **Cut where people pause, not every 30 seconds.** A cut in the middle of a word ruins the sentence on both sides. A cutter trained on this kind of Bengali talk beat a ready-made one.
- **Listen twice.** The first pass only counts the speakers. Telling the second pass how many there are stops it from inventing new ones.
- **Clean up the model's habits.** Whisper tends to repeat words, most likely when music plays. A small script removes the repeats and keeps the natural ones.

## The results

| Contest | Our place | Error on the hidden test |
|---|---|---|
| [Who spoke when](https://www.kaggle.com/competitions/dl-sprint-4-0-bengali-speaker-diarization-challenge) | 10th of 107 teams | 0.27 (diarization error rate) |
| [What was said](https://www.kaggle.com/competitions/dl-sprint-4-0-bengali-long-form-speech-recognition) | 29th of 124 teams | 0.38 (word error rate) |

Lower is better. A word error rate of 0.38 means roughly 38 mistakes for every 100 words spoken.

What we tried for the text, and how each one did on the hidden test:

| Method | Word error rate |
|---|---|
| **Our own speech cutter + Whisper** | **0.380** |
| Ready-made speech cutter (Silero) + Whisper | 0.390 |
| Noise removal + our cutter + Whisper | 0.394 |
| Silero + Whisper + a language model (Qwen) fixing the text | 0.397 |
| WhisperX | 0.79 |

Two of these surprised us. Removing the noise helped to tell speakers apart, but made the text slightly worse. Asking a language model to fix the text made it worse too.

## Which notebook does what

| Notebook | What it does |
|---|---|
| [`FOTR-longform-vad-whisper-inference`](Inference%20Notebooks/FOTR-longform-vad-whisper-inference.ipynb) | Speech to text with our own cutter, the best method |
| [`FOTR-diarization-demucs-postprocess`](Inference%20Notebooks/FOTR-diarization-demucs-postprocess.ipynb) | Finds who spoke when |
| [`FOTR-Demuscs-VAD-Whisper-longform`](Inference%20Notebooks/FOTR-Demuscs-VAD-Whisper-longform.ipynb), [`Demuscs-vad-whisper pipeline`](Inference%20Notebooks/Demuscs-vad-whisper%20pipeline.ipynb) | Speech to text with the noise removed first |
| [`FOTR-longform-qwen_correction`](Inference%20Notebooks/FOTR-longform-qwen_correction.ipynb) | Speech to text, then fixed by a language model |
| [`Fine_tune_segmentation_model`](tuning/Fine_tune_segmentation_model.ipynb), [`FOTR-diarization-finetuning-vad`](tuning/FOTR-diarization-finetuning-vad.ipynb) | Train the speech cutter |
| [`FOTR-hyperparemetertuning-pyanote`](tuning/FOTR-hyperparemetertuning-pyanote.ipynb) | Searches for the best settings |
| [`finetune-asr`](tuning/finetune-asr.ipynb) | Our attempt to train Whisper further. It made the results worse |
| [`clean_n_gram_repitation`](post%20processing/clean_n_gram_repitation.ipynb) | Removes repeated words from the text |

## Run it

The notebooks were written for Kaggle, with a GPU switched on.

1. Join the contest linked above and add its data to a new Kaggle notebook.
2. Import one of the notebooks from this repo.
3. For the speaker notebooks, accept the terms of the [pyannote model](https://huggingface.co/pyannote/speaker-diarization-community-1) on Hugging Face. Save your access token under **Kaggle → Add-ons → Secrets**, never inside the notebook.
4. Run all cells.

## Limits

- We only trained the part that finds speech. The part that recognises a voice is used as it came.
- The training data is small, so some dialects and kinds of speakers may do worse than others.
- A tool that tells voices apart can be misused to track people. Get permission before you use it on a recording.

## Team

[Epshita Jahan](https://github.com/laurefindele-o-catto), [Khandoker Md Tanjinul Islam](https://github.com/Lucius-40), [Pritom Biswas](https://github.com/Pritom2357) and [Tafsir Al Nafin](https://github.com/TafsirAlNafin138), Bangladesh University of Engineering and Technology (BUET).

```bibtex
@article{jahan2026bengali,
  title   = {An Investigation Into Various Approaches For Bengali Long-Form Speech Transcription and Bengali Speaker Diarization},
  author  = {Jahan, Epshita and Islam, Khandoker Md Tanjinul and Biswas, Pritom and Nafin, Tafsir Al},
  journal = {arXiv preprint arXiv:2603.03158},
  year    = {2026}
}
```
