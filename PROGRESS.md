# Progress log

**English** · [Deutsch](PROGRESS.de.md) · [Español](PROGRESS.es.md) · [Français](PROGRESS.fr.md) · [Русский](PROGRESS.ru.md) · [Back to README](README.md)

This page lists what is being worked on right now, which problems came up during development and how they were solved. Entries are dated and, where possible, backed by measurements. Status labels: *solved*, *in progress*, *open*.

Last updated: 8 December 2026

## Currently in progress

| Topic | State |
| --- | --- |
| Graphics card stalls of several seconds in live chat | cause found, fix being built (see below) |
| Overall test of the new brain-inspired components (fast reflex path, keeping the role stable, mixed emotions, character direction without emotion parts) | built, overall test running |
| Live test of the new inference engine in real conversation | pending |
| Measurement of the new emotion directions (drive, attachment to the user, tiredness) | prepared |
| Sleep mode: real conversation test (falling asleep in the evening, being woken from deep sleep) | built, not yet tested |
| Voice messages with a real microphone | pending |

## Problems and solutions

| Date | Problem | Solution | Result | Status |
| --- | --- | --- | --- | --- |
| 8 Dec 2026 | Generation speed limited by the inference engine | Switched from llama.cpp to the inference engine [Strata](https://github.com/Niko1221/Strata), built for this graphics card (AMD RX 6700 XT) and extended so that emotion steering can be set per request; multi-token prediction enabled | 69 to 70 tokens/s instead of 38.1 (1.8 times faster), same model and same questions; time to first token in the real chat path 0.2 to 0.9 s | solved |
| 8 Dec 2026 | Stalls of 6 to over 60 s before an answer. Measured with the driver's own counter: the graphics driver halts the card while Linux compacts or swaps memory that the card shares | Planned in Anima: fewer and fixed parking slots for set-aside contexts, reuse of existing memory blocks when switching instead of requesting new memory, skip parking when memory is low. A larger graphics memory buffer was measured and does not help | before: 32 to 64 s halt time per test run; after: pending | in progress |
| 8 Dec 2026 | The character steering direction also contained emotion components, so the character pulled the mood in one direction | Emotion components computed out of the character direction | 78 % of the style component remains; emotions now act only through their own directions | solved |
| 8 Dec 2026 | A new data file for multi-token prediction, published 7 Dec, was tested | Measured with the model in use; the previous file is kept | acceptance 56 % with the new file against 65 to 69 % with the previous one | solved |
| 8 Dec 2026 | Waiting time before idle work: Anima answered more slowly after a pause than while she was busy | No waiting period after an answer; idle work starts immediately and is interrupted by a new message. The message is already read in while the user is typing | read-in at sending time 0.1 s | solved |
| 8 Dec 2026 | Crash of the inference engine's help output (null value in the help text) | Occurs only when showing the help text, not in operation; documented | | open, does not affect operation |
| 8 Dec 2026 | Crash of the main program when shutting down: a worker thread was still computing after the model had been released | Cause identified | | open |
| 7 Dec 2026 | A graphics driver update (Mesa) broke the Vulkan backend: the GPU was no longer found because an older system library was loaded first | The program now loads the correct library before all other components | GPU found again, no further failures | solved |
| 7 Dec 2026 | No real sleep: the need for rest was a formula, not a consequence of what happened during the day | Sleep mode built in three stages: a queue of unprocessed experiences that grows during the day and is actually worked through in sleep (sorting, condensing, comparing, defusing strong emotions, fading); sleep cycles with phases; dreams stored with their source, never as facts | calibrated on real data: 74 % at 9 pm, 91 % at 11 pm, 100 % at midnight | solved; real conversation test pending |
| 7 Dec 2026 | While building sleep mode, two old faults were found: the need for rest had stopped counting on the fast path since 2 Dec, and the daily load had been stuck on "asleep" since 1 Dec | Both fixed | values move again | solved |
| 6 Dec 2026 | Memory did not reach the answers: the memory tool was used in 4 of 51 answers, activities from idle time were not known in conversation, dates were lost ("yesterday") | Action record written by the program, claim checker, time on every message, retrieval by meaning, permanent rule book, summary at shutdown | 29 of 29 automated tests | solved; real conversation test pending |
| 6 Dec 2026 | First test of self-correction: Anima replied to herself, three follow-ups to one answer, internal field names visible | At most one follow-up per answer; no follow-up if the matter has already been settled in the conversation; fields cleanly cut off | no repetition in follow-up tests | solved |
| 4 Dec 2026 | First token in live chat took 41 to 45 s, with outliers up to 51 s. Answers with emotion were re-read without emotion, memory recall blocked the answer | Emotional state kept when re-reading, recall only after a quiet period, conversation kept in place while reading along | median 1.1 s (6 Dec, 34 answers) | solved |
| 4 Dec 2026 | Start hang: switching off shortly before a start left the program waiting forever | Start waits until shutdown is complete and shows the current step and the reason for an abort | | solved |
| 4 Dec 2026 | Under strong emotion an internal thinking marker appeared verbatim in the answer | Marker blocked in output | | solved |
| 4 Dec 2026 | Returning from idle time to the conversation took 21 s | Separate contexts for conversation and idle work | 1.8 s | solved |
| 3 Dec 2026 | llama.cpp ignored steering vectors for the Qwen 4 architecture | Support added to llama.cpp | merged upstream as [pull request 33786](https://github.com/ggml-org/llama.cpp/pull/33786) on 5 Dec | solved |
| 3 Dec 2026 | Model parts pinned in main memory were pushed into compressed swap by test runs; the system stalled | Pinning only inside a memory area that is excluded from swapping | no further stalls of this kind | solved |
| 2 to 3 Dec 2026 | The model does not fit into graphics memory; model parts had to be read from the SSD (6.5 to 8.2 tokens/s) | The most used model parts are kept in main memory and loaded ahead while the user types | first token 0.6 s; 8.6 tokens/s; these parts cover 98 % of expert uses | solved, later superseded by Qwen 4 |

## Known limits of the current setup

- With the new inference engine, image input and small additional model weights are not available yet; the previous engine remains available as a switch for these.
- The error detection in chat that triggers self-correction is not yet calibrated on real conversations.
