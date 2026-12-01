---
status: accepted
date: 2026-10-23
decision-makers: Channel Owner, Business Analyst
---

# ADR-0002 Use an offline open TTS voice with a speech-recognition self-check

## Context and Problem Statement

Each episode has four or more speaking roles in Vietnamese. There is no budget for voice actors or paid voice services. Open Vietnamese TTS voices sometimes mispronounce names. How do we voice a cast reliably at no cost?

## Decision Drivers

* Zero running cost (BR-03)
* Distinct voices per role
* Measurable pronunciation quality (NFR-02)
* Licence that allows commercial use with attribution

## Considered Options

* Paid cloud TTS with several voices
* Record the owner's own voice for every role
* One open TTS voice (Piper, VAIS-1000 data set, CC BY 4.0), shifted per role, with automatic speech-recognition scoring of each take

## Decision Outcome

Chosen option: **open TTS with a recognition check**. Each role gets its own pitch, formant and tempo; every take is transcribed by an offline Vietnamese recogniser and scored by word error rate; the best of up to six takes is kept.

### Consequences

* Good: no cost; quality is measured, not guessed (mean WER about 7 %).
* Good: a separate pronunciation field fixes names the voice reads wrongly (DEF-04).
* Bad: the voice sounds synthetic; acceptable for a narrated animated format.
* Bad: attribution must appear in every description (BRL-06).
