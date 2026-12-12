# StepbyStep: learn a research paper by ear

An adaptive audio tutor for research papers, built on **Gradium** (speech) and **Gemini** (reading and lesson prep). Upload a PDF, rate what you already know, and it reads the paper aloud in one voice while a second voice explains, reminds and quizzes you at your level. Ask "I didn't get it" and you get a *different* explanation each time.

Built for the Gradium Voice Challenge. Nothing in it is specific to papers; any dense text would work.

## How it works

1. **Read:** Gemini Vision transcribes each PDF page (maths as LaTeX), pulls out figures and tables, and drops references.
2. **Level check:** it picks 8 or so prerequisite and paper-specific ideas. You rate each 1 to 3. Anything you claim to know gets one verification question.
3. **Lesson:** each passage is rewritten for speech. The **Reader** voice reads the paper's own words, and the **Tutor** voice explains, reminds and asks quick checks.
4. **Ask any time:** type a word, a question, or "all" to get a fresh explanation of that passage.
5. **Look back:** a memory map of what you know now and how you got there, plus a short review clip for tomorrow.

## Voice and prompting fixes worth knowing about

**Making maths speakable**
- Gemini rewrites each formula in words ("Q times K transposed, divided by the square root of d k"). Citations, footnote marks and symbols like `≈`, `10^-4` and `3e-4` are also rewritten.
- Formulas are wrapped in `{{ }}` and turned into comma pauses before TTS. Gradium's `<break>` tag worked but made HTTP requests about **8x slower**, so commas give the same pause at no cost.
- If Gemini returns no spoken version, `rough_speech()` converts the LaTeX itself. Raw LaTeX never reaches the voice.

**Speed and cost**
- Audio is cached by `sha1(voice | text)`, so re-running a cell never pays twice and a lesson resumes where it stopped.
- Tutor and Reader clips are synthesised in parallel (2 workers, the free plan's limit).
- The next section is prepared while you listen.
- Audio is downsampled from 48 kHz to 24 kHz (about half the size, still clear) and long turns are split into parts to stay under the notebook's output limit.
- Each section is prepared in one Gemini call and cached.

**Debuggability**
- Every Gradium session ID is logged with its exact text and word timings to `sessions.jsonl`, so any bad clip can be traced to a request.
- Every spoken turn is saved as a `.wav` and appended to `transcript.md`.

**Explanations that don't repeat**
- Each re-ask cycles through five approaches (plain words, everyday comparison, built up from something simpler, worked example, what goes wrong without it).
- Earlier explanations are passed back to Gemini as "already heard, did not work". Anything over 0.8 text similarity to one of them is rejected and regenerated.
- An `about()` check rejects explanations that drifted to another concept, and anything missing is requested again once.

**Finding the hard words**
- Jargon is found by rule, not by asking the LLM: abbreviations by capital-letter pattern, rare words by `wordfreq` Zipf score (below 3.3). The same paper gives the same list every time.
- Gemini adds only what rules can't see: phrases and ordinary words with technical meanings ("head", "attention").
- Typed words are matched forgivingly: edit distance with transpositions and a tolerance that grows with word length ("belu" becomes BLEU). Ties go to the same first letter ("ecoder" becomes encoder, not decoder), and changed letters in three-letter words are not "fixed" (CPU is not GPU).

**Staying adaptive**
- Each idea tracks a level (new, learning, solid) with spaced check-ins. A wrong answer re-explains from another angle and asks again soon.
- Reminders fire only when a passage uses an idea you are shaky on and haven't heard lately. Word reminders double their gap each time.
- Tutor text never mentions your level ("since you're new to this" is banned in the prompts).

**Figures**
- Gemini returns bounding boxes for each figure and its parts. The figure is shown faded, with each part uncovered as the tutor names it, and the current part outlined.

**Surviving flaky LLM output**
- `json_object()` scans for the first valid JSON object in a reply, even inside prose or code fences.
- `as_obj()` handles Gemini returning a list instead of an object.
- Calls fall back through a chain of models, back off on 429s, and pause between requests for free-tier limits.

## Run it

1. Open the notebook in an environment with Python 3.10+ (tested in a notebook that supports `IPython.display.Audio`).
2. Set `GRADIUM_API_KEY` and `GEMINI_API_KEY` as environment variables. Never commit them.
3. Upload your PDF and set `PAPER` in the setup cell.
4. Run cells 1, 2A to 2E, and 3 once. Then rate your knowledge (cell 4), pick unfamiliar words (cell 6), and run the lesson cell (7) again and again. Use cell 8 whenever something isn't clear.

## Limitations

- Turn-based, not live: answers are typed, and there is no speech recognition yet. Adding STT would make it conversational.
- Quality depends on Gemini's transcription of complex layouts and equations.
- Built on free-tier limits, so long papers take a few minutes to prepare.
