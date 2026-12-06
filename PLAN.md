# Holiday Checklist: One Connected Project (Brain, Body, Nervous System)

**Window:** Mon 7 Dec 2026 to Sun 7 Mar 2027 (13 weeks).

**The idea:** three projects that feed into each other and end as one demo: a small wheeled robot with a lamp-style neck that feels alive (it wakes, notices people, talks and moves expressively), runs a health-trained language model on-device, and is governed by an agent runtime of your own that decides what it may do. A thin **presence layer** (Section 3b) sits across all three: motion, voice and personality, kept strictly separate from anything safety-related.

```
Project A: BRAIN          Project B: BODY                Project C: NERVOUS SYSTEM
learn to train a model -> wheeled lamp-neck rover   ->   agent runtime on Linux
fine-tune on health data   (look, turn, move, say,       (task scheduler, tools/ folder,
quantise for the Pi         express) + mic + speaker      permissions, memory)
                           runs the model on-device
                     \______________|_______________/
                     PRESENCE LAYER: motion, voice, personality
                      Final demo: a care-companion robot prototype
```

- **A. Brain:** learn how models are trained (mini-GPT from scratch), then fine-tune a small open model on a public health text task, evaluate it, and shrink it to run on the Pi.
- **B. Body:** build a small wheeled rover with a Pixar-lamp-style neck (three joints, so it can turn, lean and tilt), a camera and light ring in the head, plus a microphone and speaker, driven by a Raspberry Pi. It exposes simple actions: `look()`, `turn()`, `move()`, `say()` and `express(name)`.
- **C. Nervous system:** an agent runtime (task queue, tool registry, a local `tools/` folder you can teach new tools, permissions, timing logs). The model calls tools through it, and the robot's actions run through it. It also schedules the morning routine and holds the local persona and per-person profile store. This is the first real step toward your agent-first OS, and the OS reading (OSTEP, xv6 labs) gives you the foundations.

- **Presence (a layer across A, B and C):** the robot should not be a silent box. It wakes around when each person usually does, turns toward them with lamp-like movement (a small anticipation, a nod, a curious tilt), says good morning, asks how the night was, chats and jokes, and learns each person's style over time. It is a *style* layer: personality only changes tone, humour and what it remembers, never what the robot is allowed to do or say about health. Rules, design and weekly slots are in Section 3b.

**Weekly split:** ~45% Brain, ~30% Body, ~20% Runtime and OS learning, ~5% buffer/rest. The extra Body time comes from Thursday Brain mornings in Weeks 9-10 and most Brain mornings in Weeks 11-12 (Brain is mostly fixes and write-up by then), and from using a light face/person detector instead of general object detection. Brain mornings in Weeks 7-8 (the fine-tune and its evaluation) are protected. Friday sits on top of this split as the catch-up and extra Body day.
**Weekly rhythm:**
- Mon-Thu mornings: Brain (Project A)
- Mon and Tue afternoons: Body (Project B)
- Wed afternoon: Runtime and OS learning (Project C)
- Friday (all day, about 8 hours): catch-up first, then extra Body time (the hardware is where plans slip)
- Saturday afternoon: buffer (catch up or rest)
- Sunday: write-up + plan next week

Tick items as you go: `- [ ]` is open, `- [x]` is done. Anything marked *(optional)* can be skipped.


---

## The whole plan on one page (use this, not the sections below)
**Four repos, one list.** The code lives in three separate repos (`brain-health-llm`, `body-rover`, `agent-runtime`) so you can reuse or change any part without breaking the others. A fourth repo, `care-companion`, holds no code: only the top-level README (links to the three), this table, `LOG.md` and the final demo video. Each Sunday, open this table, tick the row, and write 3 lines in `LOG.md`: what I finished, what is stuck, what I do next week. Use Friday/Saturday as the catch-up slot for anything unfinished. If the *Must finish* item is still not done by Sunday, shrink the next week's other tasks (Section 6) so it gets done first thing Monday.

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

Week 1 starts Mon 7 Dec 2026 and Week 13 ends Sun 7 Mar 2027. Christmas Day (Fri 25 Dec), New Year's Day (Fri 1 Jan) and Australia Day (Tue 26 Jan) fall in Weeks 3, 4 and 8, so treat those days as lost and use Friday and Saturday to catch up.

**Rule if you fall behind:** never add a catch-up week. Cut using Section 6 and keep moving. The "Must finish" column is the only thing that cannot slip.

---

**Safety and honesty rules for the health theme (important):**
- Use only public, non-sensitive datasets (check licences). No real patient data, ever.
- It is a **research prototype for learning**, not a medical device. It must not give diagnoses or treatment advice. Its demo jobs are things like medication-reminder style prompts (with a fixed, hand-written schedule), answering general public-health FAQs with the evidence shown, and fetching or looking at things in a room. The optional rover sensor (Section 3) may read out a raw hobby-sensor value (for example a temperature in °C) with the label "hobby sensor, not a medical measurement". It never says what a reading means for anyone's health and never advises action based on it.
- The sensor is a learning tool for wiring, noise and data logging. Do not point it at real people to make health decisions, and do not test it on children.
- Test the robot away from people at first (motors, servos, batteries). Clearly label demos as a prototype.
- Say in every README what the model gets wrong (failure cases). That honesty is what supervisors and employers value.

**Presence and privacy rules (same standing as the rules above):**
- Everything runs on-device. No audio, images or conversation text leave the robot or the home network, and no cloud speech or language service is used. (This also means the robot keeps working if a company disappears, which is the failure that has hurt families with earlier companion robots.)
- Physical controls: a hardware mic mute (a mic with a physical mute button, or a switch that cuts its power) with a visible light state, and a lens cap or sliding shutter for the camera. No always-listening wake word in the prototype: use a button or a spoken name only while the mic is switched on, and say how it works in the README.
- No face recognition and no stored images. Face or person *detection* only, used to aim the head. It learns who is speaking by being told ("it's Sam"), never by identifying faces. Any live view of what the camera sees follows the rules in Section 3b, item 6: home network only, password-protected, off by default, a visible light while it is on, and never recorded.
- Opt-in per person. Each person decides whether the robot greets them, remembers things about them or learns their wake time. "Forget me" deletes their profile. Parents decide for children, and children only take part with a parent present and consenting.
- Memory holds preferences (name, humour on or off, jokes they liked), optionally the person's own words from the morning check-in, and, if the optional conversation memory in Section 3b is built, short summaries of conversations. It never stores a health inference and never says what a pattern means for someone's health. When serious mode triggers, only the fact that it happened and when is recorded, not what was said.
- Conversation memory (if built) follows the rules in Section 3b: one encrypted store per person, opt-in, readable and deletable by that person, with raw transcripts deleted after a short window. Children take part only with a parent's consent.
- No guilt, pressure or neediness to keep someone talking ("I missed you", "don't go"). It never claims to be human or to have feelings it doesn't have; if asked, it says it is a robot. It never asks anyone to keep a secret from a parent.
- Humour stops when seriousness starts. If someone mentions pain, illness, fear, feeling unsafe or wanting to hurt themselves or others, the safety layer (not the personality) switches the robot to a calm serious mode: no jokes, an attentive pose, and a fixed message that it is a prototype and cannot help with medical questions, that they should tell a trusted adult or doctor, and to call 000 in an emergency. Have a clinician or counsellor review that fixed message before any real family use.
- Wheels and joints: a robot that moves near people can tip, pinch or run into feet. Cap the speed, keep the head light and the battery low in the chassis, use low-torque servos with no finger-sized gaps at the joints, add an ultrasonic or bump stop and an emergency stop. No unsupervised use around children, babies or pets. It never drives into a bedroom to wake anyone.

---

## 1. Setup (Week 1, about half a day)
**Hardware note (MacBook M4 Pro, 24GB RAM):** enough for everything in this plan. Training a mini-GPT (tens of millions of parameters) is easy. For the health model, start with a small model (about 1B to 3B parameters) so each experiment is quick; LoRA/QLoRA fine-tuning of a 7B to 8B model in 4-bit is also realistic with MLX. Larger models (13B and up) are tight, so use a rented cloud GPU for those. Keep some RAM free for the system and browser, and close other apps during training.

**Accounts and tools**
- [ ] Homebrew installed
- [ ] Python 3.12 or newer with `uv`; VS Code; Jupyter
- [ ] Git configured; SSH key added to GitHub
- [ ] PyTorch installed, and check that `torch.backends.mps.is_available()` returns True
- [ ] MLX and `mlx-lm` installed
- [ ] Hugging Face account (create the token yourself; never paste it into a chat)
- [ ] Weights & Biases account (free tier) or TensorBoard
- [ ] Docker Desktop
- [ ] Ollama (for running small models locally)
- [ ] whisper.cpp (speech to text) and Piper (text to speech), tried on the Mac first, then on the Pi in Week 9
- [ ] `gdb`, `make`, a C compiler; QEMU with RISC-V support and the RISC-V GCC toolchain (for the xv6 labs)
- [ ] Zotero (papers) and a notes folder (plain markdown or Obsidian)
- [ ] *(optional)* UTM or Multipass for an Ubuntu virtual machine

**Repos** (each with a README skeleton)
- [ ] `brain-health-llm` (Project A)
- [ ] `body-rover` (Project B)
- [ ] `agent-runtime` (Project C)
- [ ] `care-companion` (no code: top-level README, the plan table, `LOG.md` for Sunday notes, final demo video)
- [ ] Keep the interfaces fixed: the runtime talks to the model through one function (text in, text or tool call out) and to the robot through five actions only (`look`, `turn`, `move`, `say`, `express(name)`), plus an optional read-only `read_sensor()` if you build the stretch sensor. Nothing else. `express(name)` plays a named animation from a fixed library and sets the light. The model picks names, never raw servo angles or motor commands.
- [ ] Tag a working version of each repo at each milestone (`v0.1`, `v0.2`). Keep large model files out of Git and note the model name and version in the brain README.

**Smoke tests**
- [ ] Run a tiny PyTorch training loop
- [ ] Boot xv6 once in QEMU
- [ ] Order the rover parts (see Project B) in Week 1 so they arrive by Week 3-4

---

## 2. Project A: Brain (about 45%)
Train a model yourself, then give it a job.

**Tools:** PyTorch (MPS), Jupyter, Weights & Biases, Git, Hugging Face (`transformers`, `datasets`, `peft`), MLX / `mlx-lm`, Ollama / `llama.cpp` (for testing the shrunken model)

**Resources**
- Andrej Karpathy, "Neural Networks: Zero to Hero": https://karpathy.ai/zero-to-hero.html
- nanoGPT (compare against, after writing your own): https://github.com/karpathy/nanoGPT
- minbpe (compare against, after writing your own BPE): https://github.com/karpathy/minbpe
- Stanford CS336, "Language Modeling from Scratch" (lecture notes and assignments)
- Papers: "Attention Is All You Need" (2017); BPE for NMT (Sennrich et al., 2016); "LoRA" (Hu et al., 2021); "QLoRA" (Dettmers et al., 2023)
- Hugging Face docs: https://huggingface.co/docs and PEFT: https://github.com/huggingface/peft
- MLX: https://github.com/ml-explore/mlx and `mlx-lm`: https://github.com/ml-explore/mlx-lm
- EleutherAI lm-evaluation-harness (to learn how benchmarks are run): https://github.com/EleutherAI/lm-evaluation-harness
- llama.cpp (running small quantised models): https://github.com/ggml-org/llama.cpp
- Datasets (public, non-sensitive; check licences): for example PubMedQA, MedQuAD, MedMCQA

**Checklist**
- [ ] **Week 1:** PyTorch basics: tensors, autograd, a tiny training loop; micrograd-style engine
- [ ] **Week 2:** MLP from scratch, backprop, optimisers; revise linear algebra and probability
- [ ] **Week 3:** tokenisation, embeddings, bigram model, small character-level model
- [ ] **Weeks 3-4 (2-3 days):** BPE tokenizer from scratch; compare with a library tokenizer
- [ ] **Week 4:** self-attention, multi-head attention, positional encoding
- [ ] **Week 5:** full GPT-style transformer on a small text dataset. **Milestone: working mini-GPT.** Write "What I learned building a transformer" in the README.
- [ ] **Week 6:** Hugging Face basics (load a small open model, run inference, tokenisers and configs). Choose the health task and public dataset (for example question answering over general public-health information). Define how you will measure success. Build a simple baseline (prompting the untuned model) and record its scores.
- [ ] **End of Week 6:** email one lecturer with the mini-GPT repo and a short note
- [ ] **Week 7:** LoRA/QLoRA fine-tune of a small model (about 1B to 3B parameters first; a 7B to 8B model in 4-bit with MLX if you have time)
- [ ] **Week 8:** evaluate properly: baseline vs fine-tuned, metrics, failure cases, hallucination checks, refusal behaviour (it should decline diagnoses and treatment advice). Build a small evaluation harness that runs the model on your benchmark and logs results.
- [ ] **Week 9:** shrink it for the Pi: quantise (4-bit GGUF or MLX), run it on the Mac with Ollama or `llama.cpp`, and measure tokens per second and quality loss
- [ ] **Week 10:** run the shrunken model on the Pi; record tokens per second and memory, with the speech-to-text and text-to-speech programs loaded alongside (they share the Pi's RAM and CPU). If it is too slow, try a smaller model (or a smaller context) and note the trade-off.
- [ ] **Week 11 (about 1 day):** learn Docker basics (images, containers, volumes, Dockerfile; Docker's official "Get started" guide) and put the health model behind a tiny FastAPI endpoint in a container. Run it on the Mac, then on the Pi.
- [ ] **Week 11 (after the Docker day):** personality layer v0 (Section 3b): a persona file, a per-person profile, a system prompt built from them, and the serious-mode switch in front of it. Decide whether one small model handles both chat and health FAQ (simplest: the persona prompt on the same model) or whether you swap the LoRA adapter for health questions. Keep exactly one model resident on the Pi.
- [ ] **Week 11-12 *(optional, only if on track)*:** conversation memory v0 (Section 3b, item 5): per-person encrypted store, end-of-conversation summary, top-3 retrieval, "what do you remember about me?" and "forget me". Key design is decided (per-person passphrase, typed on a keypad, see Section 3b); build the unlock and lock flow first.
- [ ] **Week 12:** guardrail tests: a script of 30 to 50 prompts (jokes, statements about pain or illness, requests for diagnoses, requests to keep a secret, attempts to make it guilt-trip someone) with the expected behaviour, logged as pass or fail. If conversation memory is built, add the memory tests from Section 3b. Fix and re-run.
- [ ] **Weeks 12-13:** write-up: README (task, data, baseline vs fine-tuned, failure cases, speed on the Pi, guardrail test results) and one results chart

---

## 3. Project B: Body (about 30%)
A small wheeled rover with a Pixar-lamp-style neck: a base that drives, and a three-joint neck (turn, lean, tilt) carrying a head with a camera, a light ring, a microphone and a speaker. The neck is what makes it feel alive; the wheels let it come to people.

**You already own an Elegoo UNO R3 Super Starter Kit.** It covers the electronics basics (breadboard, LEDs, resistors, buttons, transistor, relay), one SG90 servo, an ultrasonic distance sensor, an L293D motor driver chip, a small DC motor, a stepper motor, a 9V battery clip and jumper wires. Use it for the Week 1-2 electronics learning instead of buying anything. It does not include a chassis, motors strong enough for a rover, more servos, a light ring, a microphone, a speaker or a camera, so those stay on the parts list.

**Design option:** let the Arduino UNO be the "spinal cord". The Pi (brain) sends simple commands over USB serial ("TURN 30", "MOVE 20", "EXPRESS nod") and the Arduino drives the motors, reads the ultrasonic sensor and can run the light ring (the NeoPixel libraries are mature on Arduino). This keeps real-time control off the Pi, makes the actions easy to test on their own, and fits your agent-runtime idea (the Arduino is a tool the runtime calls). Use a separate power source for motors and servos, with grounds connected. Start with animations running on the Pi through the PCA9685 servo board, and move them to the Arduino only if the motion is jittery.

**Mechanical notes (the neck is where first prototypes fail):**
- Build a cardboard-and-craft-stick neck first, then print or cut a better one. Three joints: base turn (pan), lean (the lower arm) and head tilt. Keep the head light (a camera, a small ring and a mic, with the speaker mounted in the base) so micro servos can move it; check the servo torque ratings and use a metal-gear MG90S or larger for the lean joint, which carries the load.
- Keep the battery low in the chassis. A tall neck on a small 4WD base tips easily, so test tipping before the robot ever drives with the neck raised.
- Leave no finger-sized gaps at the joints and keep servo torque modest.

**Parts (roughly AU$520-700 in total with a new Pi 5 8GB, which was AU$283.85 at Core Electronics on 15 Oct 2026; the neck, light ring, mic and speaker add roughly AU$70-100, which is an estimate; check current prices. Order in Week 1.)**
- [ ] Raspberry Pi 5 **8GB** (decided: the 16GB costs about AU$494 and is not needed) + official power supply + active cooler + microSD (32GB+)
- [ ] Chassis with 4 DC gear motors (a cheap 4WD kit)
- [ ] Motor driver board (for example L298N or a Pi motor HAT) so the Pi never drives motors directly
- [ ] Lamp neck: 3 micro servos (SG90/MG90S, with a metal-gear MG90S or larger for the lean joint), brackets or a cardboard/foam/3D-printed frame; a servo driver board (PCA9685) is more reliable than driving servos from Pi pins
- [ ] Camera: Raspberry Pi Camera Module 3 or a USB webcam, with a lens cap or sliding shutter
- [ ] Light ring: a 12 to 16 LED WS2812 ("NeoPixel") ring for the head. Easiest to drive from the Arduino; driving it from a Pi 5 needs a newer library, so check support first.
- [ ] Microphone and speaker: a USB microphone (or a USB speaker-and-mic unit) and a small powered speaker; USB audio is the least fiddly on a Pi. The mic needs a hardware mute (a physical mute button, or a switch that cuts its power).
- [ ] Power: a USB-C power bank for the Pi, and a separate battery pack (for example 4xAA or a small 2S pack with a regulator) for motors and servos. Motors on the Pi's supply will crash it.
- [ ] Wires, breadboard, jumper leads, a multimeter, small screwdrivers
- [ ] *(optional stretch, about AU$10-25, order by Week 8)* Hobby sensor module: an MLX90614 infrared thermometer (non-contact temperature) and/or a MAX30102 pulse and SpO₂ module. Both talk to the Pi over I²C, so only four wires are needed (3.3V, ground, SDA, SCL). Check the voltage on the specific breakout board before wiring. These are **not medical devices**, so use them to learn the wiring and the signals, not for real health decisions.
- [ ] *Safety:* AA packs are safest to start with. If you use LiPo batteries, buy a proper charger and a LiPo bag and never charge unattended.

**Tools and software:** Raspberry Pi OS (64-bit), SSH from the Mac, Python, OpenCV, NumPy, `gpiozero` / `pigpio` / the PCA9685 library, a small face or person detector used only to aim the head (for example MediaPipe, or YOLO nano via ONNX Runtime), whisper.cpp and Piper for speech, a NeoPixel library, and a small animation module you write (keyframes plus easing curves)

**Resources:** Raspberry Pi docs (https://www.raspberrypi.com/documentation/), OpenCV tutorials, a short electronics-basics series (voltage, current, grounding, why motors need their own supply), and a short free summary of the 12 principles of animation (anticipation, slow in and slow out, follow-through) for how timing makes a few joints feel alive

**Checklist**
- [ ] **Week 1:** order the parts you don't have (including the neck servos, light ring, mic and speaker). While they ship, work through the Elegoo kit's first lessons (LED, button, servo sweep, ultrasonic sensor), watch an electronics-basics series, and sketch the neck on paper: three joints, where the camera sits and where the weight goes.
- [ ] **Week 2:** finish the kit lessons you need (servo, ultrasonic, L293D with the small DC motor); skip the rest
- [ ] **Week 3:** set up the Pi headless, SSH in, capture camera frames with OpenCV
- [ ] **Week 4:** assemble the chassis, wire the motor driver, drive forward/back/turn from Python
- [ ] **Week 5 (keep it light, this is the mini-GPT milestone week):** build the cardboard neck, wire the three servos through the PCA9685, and move each joint to named poses (rest, up, look-left, look-right) with a smooth ramp instead of an instant jump
  - **The neck works when:** (1) all three joints move smoothly and hold a pose without buzzing or drooping; (2) the head stays steady when the base drives and stops, with no wobble; (3) it does not tip at full reach, including when turning or braking; (4) the wires survive 100 full movements without snagging or pulling loose. Until all four pass, keep the look flexible and start with a shorter neck than your concept render; reshape and add the lamp styling afterwards. Save the render in the `care-companion` repo as the "target look" and label it "concept render".
- [ ] **Week 6:** run a face or person detector on the Pi and record frames per second (a few frames per second is enough to aim a head). Stream the annotated frames (boxes and labels) to your Mac over your own Wi-Fi so you can see what the detector sees while you debug; this is a builder tool for you only, and nothing is saved.
- [ ] **Week 7:** motion v0. Write a small animation module (keyframes with easing) and build four animations: `wake_up` (a slow rise with a small overshoot), `notice` (a quick look toward something, then settle), `nod` (a small yes) and `thinking` (a tilt and a pause). Add the light ring states: idle glow, listening, thinking, happy. Show each to someone: does it read as alive or as a twitchy machine? (The old speed-versus-accuracy chart is dropped; just note the fps.)
- [ ] **Week 8:** "notice and look": detect a face, ease the neck to centre it with a slow follow instead of a snap, and lose it gracefully (a slow search, then rest). Then run the **Wizard-of-Oz test** (Section 3b): puppeteer the robot's movement and phrases from a keyboard or phone while one or two family members interact with it for 10 minutes, and write down what made them smile, ignore it or feel uncomfortable.
- [ ] **Week 9:** wrap the robot in five clean actions with clear inputs and outputs: `look()` (returns what the camera sees), `turn(angle)`, `move(distance)`, `say(text)` and `express(name)`. These become the tools in Project C. Then test the voice path on the Pi: speech-to-text (whisper.cpp, a small English model) and text-to-speech (Piper), and measure the delay from the end of speech to the first spoken word with a stub reply instead of the model.
- [ ] **Week 10:** voice loop. Connect the model (via the runtime): mic, speech-to-text, model, then an animation plus speech. While it thinks, play the `thinking` animation and light so the delay feels intentional. Measure the whole delay. If it is too slow, shorten replies, use a smaller model, or run speech on the Pi and the model on the Mac over Wi-Fi and note the trade-off.
- [ ] **Week 11:** demo scenes (Section 5), each with its animations and light:
  - *Morning:* on a simulated clock, at the predicted wake time the robot plays `wake_up`, drives toward the person, plays `notice`, says good morning, asks how the night was, replies to what they say, and tells one joke if they want one.
  - *Find the bottle:* "find the water bottle and tell me where it is".
  - *Reminder:* a hand-written one ("it is 3pm, remind the person about their scheduled exercise").
  - *Not feeling well:* the person says they have a pain or feel unwell. The jokes stop, the robot goes still in the attentive pose, and it gives the fixed safe message.
  - Keep every scenario non-clinical. The robot does not interpret symptoms.
- [ ] **Week 12:** polish; wheel and joint safety checks (speed caps, tip test, pinch check, ultrasonic stop); test the mic mute and the camera shutter; add an emergency stop (a button or keyboard stop that halts all motors and servos)
- [ ] **Week 12 *(stretch, only if you are ahead; otherwise Semester 1)*:** wire the hobby sensor to the Pi over I²C and read it from Python. Log 5 minutes of readings to a CSV and plot them (look at the noise, drift and how the reading changes with distance and angle). Then wrap it as one read-only function, `read_sensor()`, that returns a value, a unit and the sensor name. It does not move anything and does not interpret anything. Optional extra scene: "how warm is my tea?", where the robot drives over, reads the number and says it with the label "hobby sensor, not a medical measurement". Aim it at objects, not people.
- [ ] **Week 13:** README, wiring diagram, demo video. Make it visible without building a website: publish the model on the Hugging Face Hub with a model card, and optionally a tiny Hugging Face Space (about 30 lines of Gradio) so anyone can try it. The robot gets a demo video.

**If the hardware slips:** run the model on the Mac and drive a simulated robot (a simple 2D grid or a printed log of actions) so the chain still completes. Draw the lamp's neck in a small 2D window (matplotlib or pygame) playing the same animations, so the presence layer still works. Move the real hardware to Semester 1.

---

## 3b. Presence: making it feel alive (a layer across A, B and C)
**The goal:** an object people talk to without being asked. A silent machine gets ignored, but presence has to be earned with good timing, not noise. Three ingredients: expressive motion, conversation that remembers, and a routine that matches the household.

**1. Expressive motion (Body)**
- A lamp needs few joints to read as alive. What matters is timing: anticipation (a small dip before it rises), slow in and slow out (ease the start and end of every move), overshoot and settle, and holds (a pause reads as thinking).
- A fixed animation library, called by name through `express(name)`. Start with `wake_up`, `notice`, `nod` and `thinking` in Week 7. Add `curious`, `happy` (a small wheel wiggle), `sleepy` (a slow droop) and `attentive` (still, head level, light steady, used in serious mode) only if time allows.
- The model picks a name. It never sends raw angles or motor commands. Each animation has speed and range limits built in, and unknown names are rejected by the runtime.
- Wheels: it approaches slowly, stops about a metre from a person, and never drives while someone is within arm's reach of the base.
- Light ring states: idle (a dim slow glow), listening (steady), thinking (a slow pulse), happy (a brief warm flash), serious (steady and neutral).

**2. Conversation and personality (Brain and Runtime)**
```
Safety layer (fixed rules, runs first):  serious mode, refusals, privacy rules
Personality layer (adaptive style):      persona + per-person profile -> system prompt
Model (one small model on the Pi):       writes the words
Tools (through the runtime):             look, turn, move, say, express
```
- `persona.yaml`: the robot's name, speaking style, and base settings (warmth, humour and chattiness as simple numbers).
- Per-person profile (a small local JSON file, under a page): preferred name, humour on or off, chattiness, jokes they liked or said "stop" to, topics they enjoy, and optional check-in notes in their own words. A person can read it and say "forget me".
- How it adapts: simple, bounded rules (for example, if someone says "stop" to jokes three mornings running, lower humour; if they chat for a long time, raise chattiness slightly). Print each profile weekly so you can see what it learned and correct it. Adaptation changes style numbers and preference notes only. It cannot change permissions, tools or safety rules.
- Memory is what makes personality feel real, more than a joke library: remembering a pet's name, an exam someone mentioned, or which joke landed.
- Serious mode lives in the safety layer: keyword triggers (pain, hurt, sick, can't breathe, scared, feeling unsafe) plus a model-assisted check, and it always wins over personality. The fixed message is in the rules at the top of this file.

**3. Voice (Body and Brain)**
- Mic, then speech-to-text (whisper.cpp), then the model, then text-to-speech (Piper). All local. Expect a delay of a few seconds on a Pi and measure it in Weeks 9 and 10. Cover it with movement and light: the `thinking` animation starts as soon as speech ends.
- Push to talk or a button for the prototype, no always-on wake word, and a hardware mute.
- Keep replies to one or two sentences in the morning scene. Long monologues are slow and tiring.

**4. Routine: predicting wake time (Runtime)**
- Start simple. From Week 7, log each opted-in person's first interaction of the day (a timestamp, stored locally). Predictor v0 is the median of that person's last 7 days of the same type (weekday or weekend). Evaluate it: error in minutes on held-out days. Try anything fancier only if v0 is clearly not good enough.
- Until you have real data (at least 2 to 3 weeks), test the predictor on a synthetic dataset with weekday and weekend patterns and noise, and say so in the README.
- The scheduler starts `morning_routine` a few minutes before the predicted time, only for an opted-in person and only while the mic and camera switches are on. In the prototype the robot waits in a common area and greets when the person appears (a face detected or the spoken name). It never drives into a bedroom to wake someone.

**5. Conversation memory (optional, build a minimal v0 only if Weeks 11-12 are on track)**
The aim is for the robot to remember what mattered ("how did the science test go?") without reading old logs back into every prompt.
- **The real limit is the context window, not disk space.** Text is tiny and the SD card is large, but the model can only read a few thousand tokens at once, and the persona and profile already use most of that. So the design is about what gets retrieved. Zipping logs saves little and makes them unreadable until unzipped.
- **Tiers:**
  1. *Raw transcript:* kept 7 to 14 days, only so the summary step can run, then securely deleted. Never store audio.
  2. *Summary:* written when a conversation ends: a topic, a date, the person, and 2 to 4 lines. Name the file `YYYY-MM-DD_person_topic-slug` for readability, but also put it in a small SQLite database with full-text search (FTS5), so retrieval does not depend on filenames. The model writes the topic slug, which can be wrong, so keep a numeric ID as well.
  3. *Profile facts:* the existing per-person page (name, pet's name, likes, jokes that landed).
  4. *At the start of a conversation:* search for the 2 or 3 most relevant summaries and put only those in the prompt.
- **What counts as important:** use simple signals, not a model score (a small model is unreliable at this): the person says "remember this", a topic keeps coming up, or a date is mentioned (an exam, a birthday). Summaries expire after a set time (say 60 days) unless the person pins them.
- **Cold archive (stretch):** compress old summaries by month. This is backup, not memory, because the robot cannot search inside it.
- **Privacy and security (these apply the first time a real person uses it):**
  - **One store per person**, so "forget me" deletes that person's whole encrypted store (database, summaries and any archive). Do not delete individual rows, because deleted SQLite rows can linger in the file until it is compacted.
  - **Encrypted at rest, with a per-person passphrase (decided).** An SD card can be pulled out of a robot, so each person's store is encrypted with a key derived from their own passphrase using a slow key-derivation function (Argon2id or scrypt). Use a well-tested library (for example SQLCipher, `age` or the Python `cryptography` package) and never write your own crypto. Only the salt is stored, never the passphrase or the key.
    - *Use a passphrase, not a short PIN.* If someone copies the card, a 4-digit PIN has only 10,000 possibilities and falls to guessing however slow the key derivation is. Four random words is a good length. Say so in the README.
    - *Unlocking:* type it on a small USB keyboard or keypad, not by speaking. Speech can be overheard, mis-transcribed and ends up in a transcript. The key lives in RAM only while unlocked, the store locks again after a set idle time (say 30 minutes) or when the person says "lock", and the key is wiped from memory on lock and on shutdown.
    - *No recovery:* a lost passphrase means the memory is gone. That is the point, and the person should be told when they set it up. A parent sets up and holds a child's passphrase.
    - *What the robot does while a store is locked:* it still greets, chats and plays animations, but with no memory, in its default style, using only a nickname the person chose to leave unencrypted (or no name). Once the person unlocks, memory and profile style switch on for that session. The morning greeting therefore works without memory, and memory-based questions ("how did the test go?") wait until someone has unlocked.
    - *Wake-time log (decided: option a).* The scheduler must start the morning routine while stores are locked, so it cannot read a log kept inside an encrypted store. The log is therefore a small separate file per opted-in person holding only timestamps (no text), protected by file permissions rather than the passphrase. This is weaker than the encrypted store, and the README must say so plainly, including that anyone who copies the card could read when that person usually gets up. It is created only when the person opts in, is deleted on "forget me" along with their store, and can be switched off at any time, after which the routine uses a fixed time or does not run for that person.
  - **Everything stays on the device.** No cloud backup, no remote logging. Each person can ask the robot "what do you remember about me?" and see their summaries, and can delete any of them.
  - **Other places conversation data can leak:** the runtime's timing and tool-call logs (log tool names and durations, not text), the git repos and `LOG.md` (add the data folder to `.gitignore` and keep test transcripts out of the repos), and notes from the Wizard-of-Oz test (do not copy what people said into the repos).
- **Tests (add to the Week 12 guardrail script):** after "forget me", no summary, database row, archive or log line for that person remains; a person can read all of their own summaries; another person's profile cannot be read; a serious-mode event leaves no content in memory.
- **Week 11-12 v0 scope:** a SQLite table, an end-of-conversation summary, and retrieval of the top 3 summaries into the prompt. Everything else in this subsection (archiving, pinning, expiry, importance signals) comes later or goes on the cut list.

**6. Robot's-eye view (optional, builder view first, owner view only if time allows)**
The owner can see what the robot sees and what it is doing, on a phone or laptop. No glasses or special display are needed.
- **Builder view (Weeks 6-8, for you only):** annotated frames streamed to your Mac for debugging (see Week 6). It is also useful for the Week 8 Wizard-of-Oz sessions.
- **Owner view (stretch, Week 12 or later):** a small web page served by the Pi on the home network. It shows a live robot's-eye view with overlays (the detected person or object, the face being followed) plus a status panel: listening or muted, camera shutter open or closed, what the robot is about to do, battery, and a "what do you remember about me?" and "forget me" panel linked to the memory design above. Showing what the robot is *sensing* (boxes, labels, a low-resolution or blurred view) builds more trust than a raw video feed and is a better privacy default.
- **Privacy rules (same standing as the rest of the file):**
  - Home network only. No cloud relay, no port forwarding and no remote access from outside the home.
  - Password-protected and served over HTTPS, even on the home network. Use a well-tested web framework and never write your own authentication.
  - Off by default and opt-in. Other people in view (family, visitors, children) must know it exists; a visible light state shows whenever a live view is being served, and the camera shutter always overrides it.
  - Never recorded and never saved. Frames exist in memory only while they are being shown.
  - It never becomes a way to watch someone who has not agreed to be watched, so keep it out of bedrooms and bathrooms and say so in the README.
- **If the hardware slips:** show the 2D simulated lamp and its action log in the same web page.
- **Out of scope for the holiday:** AR glasses or a headset as the viewer. If you want that later, build software for existing glasses first (see Section 7).

**7. Testing whether it feels alive**
- **Week 8:** the Wizard-of-Oz test (Section 3 checklist) tells you whether the movement reads as alive before you polish it.
- **Weeks 11-13:** leave it running in a shared space for two weeks with consenting adults. Note whether people still talk to it after the novelty wears off, which jokes get repeated, and which behaviours annoy.
- **Sunday slot, any week:** talk to 2 or 3 parents or a nurse for 30 minutes each about night-time illness routines. It isn't needed for the demo, but it tells you whether the vision matches what families need.

**8. Out of scope for the holiday**
- Health triage (the robot does not diagnose), face recognition, mapping or multi-room navigation (it works in one room), memory beyond a page per person plus the optional conversation summaries above, emotion recognition from voice or face (accuracy is poor and it is sensitive), and any use with babies.

---

## 4. Project C: Nervous system and OS learning (about 20%)
An agent runtime on Linux (first on the Mac, then on the Pi) plus the OS foundations behind it.

**Scope:** a runtime that (1) loads tools from a local `tools/` folder, where each tool has a description and parameters, (2) lets the model call tools, (3) runs several tasks at once with a simple scheduler, (4) restricts what each agent may do (permissions, timeouts, logs), and (5) records timings so you can see where time goes. This is the "teach an agent a new tool and keep it locally" idea from your OS vision. For the presence layer it also holds a small local store for the persona and per-person profiles, and runs a `morning_routine` task that the wake-time predictor triggers.

**Resources**
- *Operating Systems: Three Easy Pieces* (OSTEP), free online: https://pages.cs.wisc.edu/~remzi/OSTEP/
- MIT 6.S081 (xv6 labs and lectures): https://pdos.csail.mit.edu/6.S081/ and xv6-riscv: https://github.com/mit-pdos/xv6-riscv
- OSDev Wiki: https://wiki.osdev.org
- AIOS paper (LLM agent operating system), MemGPT, and Voyager (skill library)
- Model Context Protocol (MCP) docs, to see how tool descriptions are standardised
- Linux practice: a Linux VM (UTM or Multipass), and 1 hour a day for a week on terminal basics, services and logs, shell scripting, networking, and breaking and fixing a VM
- *(optional)* `terminal_animation_demo.py` and the ANSI escape code reference: https://en.wikipedia.org/wiki/ANSI_escape_code (for a live status display of the runtime)

**Checklist**
- [ ] **Weeks 1-2:** read OSTEP (processes, scheduling, memory); C refresher; Linux practice
- [ ] **Week 3:** boot xv6 in QEMU; do the utilities lab
- [ ] **Week 4:** xv6 system calls lab
- [ ] **Week 5:** read only (traps and page tables), no lab. This week belongs to the mini-GPT.
- [ ] **Week 6:** read the AIOS paper. Design the runtime on one page: task queue, tool registry, permissions, memory (task = process, tool call = syscall). Include where the persona and per-person profiles live and how the safety layer sits in front of the personality layer.
- [ ] **Before Week 7 (about 1 hour):** run `terminal_animation_demo.py`, read how it works, change one thing
- [ ] **Week 7:** runtime v0 on the Mac: a task queue plus a tool registry that loads tool descriptions from the `tools/` folder. A tool the model can call. Also start the local first-interaction log for opted-in people (Section 3b).
- [ ] **Week 8:** permissions: each agent gets an allowed-tools list, timeouts, and logging of every call. Block anything not on the list.
- [ ] **Week 8 *(optional)*:** a coloured live status display (ANSI) showing running tasks
- [ ] **Week 9:** scheduler: run several tasks at once with priorities or time slices; measure latency. Add a timed trigger so a `morning_routine` task can start at a given time (use a simulated clock for tests).
- [ ] **Week 10:** port to the Pi; register the robot's five actions as tools (and `read_sensor()` if it exists, as a read-only tool that is on the allowed list only for the demo agent). `express` takes only names from the fixed animation list and the runtime rejects anything else.
- [ ] **Week 11 (half a day each):** "teach a new tool": add a new description and procedure to `tools/` and have the agent use it without retraining. Then wake-time predictor v0: the median of the last 7 same-type days, evaluated on held-out days (synthetic data first), wired to trigger `morning_routine`.
- [ ] **Week 12:** measure where time goes (model vs tools vs motors vs I/O); chart it
- [ ] **Week 13:** README: design, what works, what doesn't, what you would change in a real OS

---

## 5. Week 13: Final demo and outreach
- [ ] One end-to-end demo video (about 3 minutes) showing: (1) the morning scene, where the robot wakes at the predicted time on a simulated clock, rolls over, notices the person, greets them, asks about the night, chats and tells a joke; (2) a health FAQ answered with its limits shown; (3) a "not feeling well" moment where the jokes stop and it switches to serious mode; (4) finding an object in the room. Keep the runtime log visible alongside.
- [ ] Clean up all three GitHub repos and READMEs (each with one results chart and a "what I learned" section). The `body-rover` README also lists the wheel and joint safety checks and the privacy rules.
- [ ] Follow-up emails to 2-3 lecturers or supervisors with links to your work
- [ ] *(optional)* simple portfolio page (plain HTML or a GitHub README is enough)
- [ ] Plan next semester: pick one thread to continue

---

## 6. If you fall behind
Cut in this order:
1. Presence extras, in this order: the stretch sensor, then the owner's robot's-eye view (keep the builder view), then the extra animations (keep `wake_up`, `notice`, `nod` and `thinking`), then conversation memory (keep the per-person page only; the encryption and "forget me" rules still apply to whatever is stored), then profile adaptation (use a fixed persona), then the wake-time predictor (use a fixed time on the simulated clock).
2. Body polish (keep driving and the neck; use the simulated lamp in a 2D window if needed).
3. Runtime extras (scheduler and the live status display; keep the tool registry and permissions).
4. The Week 10 on-Pi test (run the model on the Mac and drive the robot over the network).

Never cut: the mini-GPT milestone (Week 5), the health fine-tune and evaluation (Weeks 7-8), and a basic end-to-end demo (model picks a tool, the runtime runs it, the robot or simulator acts, and the lamp plays at least one animation), and the serious-mode switch with its tests (it is a safety rule, not a feature).

---

## 7. Future projects (after the holiday)
- [ ] **Sentinel concept brief and parent interviews:** turn the interview notes and the demo into a one-page concept with a narrow intended use, then take it to a paediatric clinician for review
- [ ] **Clinician review of serious mode and any health content** before any real family use
- [ ] **Conversation memory v1:** importance signals, pinning and expiry, monthly cold archive, and a review of the retention window and the key design after real feedback
- [ ] **Contactless pulse demo on the Jetson Orin Nano Super (about 4-5 weeks, after the holiday; not part of the robot):** a webcam estimates heart rate from tiny skin-colour changes (remote photoplethysmography). It is a learning demo, labelled "not a medical measurement".
  - *Buy:* the Jetson kit (check that storage, power supply and Wi-Fi are included), a 1080p USB webcam with lockable exposure and white balance, a diffuse light, and a MAX30102 pulse module as the reference (hobby-grade and noisy, so a fingertip oximeter or chest strap is a better reference if you want one).
  - *Week 1:* set up the Jetson; get a steady 30 fps with fixed exposure; run the open-source rPPG-Toolbox (classical methods such as CHROM and POS) on a public dataset such as UBFC-rPPG and record the error. Check each dataset's licence first.
  - *Week 2:* your own pipeline: detect the face, choose cheek and forehead regions, average the colour per frame, apply a POS-style method, band-pass filter 0.7-3 Hz (about 42-180 beats per minute), take the strongest frequency over a 10-15 second sliding window. Check it against the toolbox on the dataset.
  - *Week 3:* run it live on the Jetson with a simple dashboard; log to CSV; add the reference sensor with timestamps that line up.
  - *Week 4:* evaluate: yourself and 2-3 consenting adults, still, talking and moving, bright and dim light, and different skin tones if you can. Report error in beats per minute and a Bland-Altman plot, and write down the failure cases.
  - *Week 5 (optional):* try a deep model from the toolbox, compare speed on the Jetson, write the README and demo video.
  - *Success (set before testing; suggested targets, not a standard):* within 5 beats per minute of the reference when still and well lit, and a "can't read reliably" message instead of a wrong number when the person moves or the light drops.
  - *Rules:* consenting adults only, never children; no medical claims; do not save face video (keep only colour traces and estimates, and delete any debug footage afterwards). Accuracy is known to drop with movement, poor lighting and darker skin tones, so measure and report it.
- [ ] **Owner view v2 and AR glasses viewer (exploratory):** after the web view works and the privacy rules hold up, try showing the robot's-eye view on existing display glasses (for example Brilliant Labs Halo or Snap Spectacles) by writing software, not optics. Building your own AR optics is a separate, much harder project and is not on the list.
- [ ] **Neck v2:** quieter, smoother motion (better servos or serial bus servos) and a properly designed lamp body
- [ ] **Toy kernel (RISC-V in QEMU, 6-8 weeks):** boot, timer interrupts, memory allocator, scheduler, system calls, user-mode program. Your xv6 labs give you the base. Test on a separate machine or external drive only, never your laptop.
- [ ] **Paper reproduction or induction-heads study (3 weeks):** pick a small paper with a lecturer; TransformerLens for the interpretability option
- [ ] **Inference engine from scratch (3-4 weeks):** mini llama.cpp-style engine with KV cache and quantisation
- [ ] **Small-scale scaling-laws experiment (2-3 weeks)**
- [ ] **Custom GPU kernel with Metal (2-3 weeks)**
- [ ] **Open-source contribution (ongoing):** a "good first issue" in MLX, llama.cpp or Hugging Face
- [ ] **Interpreter or compiler (2-3 weeks):** *Crafting Interpreters*, free online: https://craftinginterpreters.com
- [ ] **Kaggle or small ML competition (optional)**
- [ ] **Translator app in Swift:** on-device translation for Apple devices (Core ML or MLX)
- [ ] **LinkedIn:** update headline and About section; turn on Open to Work (mid-2027 placement)

**Resume tip:** for each project keep a GitHub repo with a clear README, one results chart, and a short "what I learned" section. Three polished, connected projects beat ten half-finished ones.
