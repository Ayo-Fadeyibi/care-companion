> **Research prototype for learning.** It is not a medical device and must not give diagnoses or treatment advice. No real patient data is used anywhere in this project.

# care-companion

A small wheeled robot with a lamp-style neck that feels alive: it notices people, talks and moves expressively, runs a health-trained language model on-device, and is governed by an agent runtime that decides what it may do. A thin presence layer (motion, voice, personality) sits across all three projects and is kept strictly separate from anything safety-related.

This repo holds no code: the top-level README, the plan table, `LOG.md`, the full plan, and the final demo video.

## The three projects
- **Brain:** `brain-health-llm` (replace with your repo link)
- **Body:** `body-rover` (replace with your repo link)
- **Nervous system:** `agent-runtime` (replace with your repo link)

## The plan on one page

| Week | Dates | Brain (mornings) | Body (Mon/Tue pm) | Runtime (Wed pm) | **Must finish this week** |
|---|---|---|---|---|---|
| 1 | 7-13 Dec | PyTorch basics | Order parts (incl. neck servo, light ring, mic, speaker) | OSTEP reading | Parts ordered; tiny training loop runs |
| 2 | 14-20 Dec | MLP and backprop | Electronics basics | OSTEP + Linux practice | MLP trained from scratch |
| 3 | 21-27 Dec | Tokenisation, bigram model, BPE | Pi set up, camera frames | Boot xv6, utilities lab | Pi streams camera frames |
| 4 | 28 Dec-3 Jan | Self-attention | Drive the motors | xv6 syscalls lab | Rover drives from Python |
| 5 | 4-10 Jan | **Mini-GPT milestone** | Lamp neck: three joints move smoothly, passes the four neck checks (light week) | Read only | **Mini-GPT works** |
| 6 | 11-17 Jan | HF basics, health dataset, baseline; email lecturer | Face/person detector on Pi, fps | AIOS paper, one-page design (incl. persona and profile store) | Baseline score recorded |
| 7 | 18-24 Jan | LoRA/QLoRA fine-tune | Motion v0: four animations with easing, light ring states | Runtime v0 (tool registry); start first-interaction log | Fine-tuned model saved |
| 8 | 25-31 Jan | Evaluate, failure cases | "Notice and look" loop; Wizard-of-Oz test with family | Permissions and logging | **Fine-tune evaluated** |
| 9 | 1-7 Feb | Shrink to 4-bit, test on Mac (Thu: voice test) | Five actions; speech-to-text and text-to-speech on the Pi | Scheduler with timed trigger | Five actions work |
| 10 | 8-14 Feb | Run model on Pi (Thu: voice loop) | Voice loop: mic, model, animation, speech | Port runtime to Pi | Model runs on the Pi |
| 11 | 15-21 Feb | Personality layer and serious mode (plus 1 Docker day) | Demo scenes (morning, find object, reminder, not feeling well) | Teach a new tool; wake-time predictor v0 | Model picks a tool, robot acts |
| 12 | 22-28 Feb | Guardrail tests; write-up | Polish, wheel safety, mic mute, emergency stop | Measure where time goes | Demo runs end to end |
| 13 | 1-7 Mar | Final README | Demo video | Final README | **Demo video + 3 READMEs** |

Week 1 starts Mon 7 Dec 2026 and Week 13 ends Sun 7 Mar 2027. The *Must finish* column is the only thing that cannot slip. If you fall behind, cut using Section 6 of `PLAN.md` and never add a catch-up week.

## How to use this repo
Each Sunday: open the table, tick the row, and write 3 lines in `LOG.md` (what I finished, what is stuck, what I do next week). Use Friday and Saturday to catch up. If the *Must finish* item is not done by Sunday, shrink next week's other tasks so it gets done first thing Monday.

## Rules that apply everywhere
- Public, non-sensitive data only. No real patient data.
- It must not give diagnoses or treatment advice. Serious mode (calm, no jokes, a fixed message) always overrides personality.
- Everything runs on-device. Microphone hardware mute and a camera shutter. Opt-in per person; "forget me" deletes everything about them.
- Only test with consenting adults. Never with children, and not unsupervised around them.

## Demo video
Add the final demo video here, or link to it. Large files: use Git LFS or link instead of committing the file.

## Files
- `PLAN.md` the full plan
- `LOG.md` the weekly log
- `assets/` the target-look concept render (label it "concept render") and the demo video
