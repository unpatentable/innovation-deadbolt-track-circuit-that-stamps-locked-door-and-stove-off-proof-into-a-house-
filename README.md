# Deadbolt Track Circuit That Stamps Locked Door and Stove-Off Proof into a House Key

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Social & Organizational Systems](https://unpatentable.org/innovation/?domain=social-organizational-systems)
**Subdomain:** [Psychological Resilience](https://unpatentable.org/innovation/?domain=social-organizational-systems&subdomain=psychological-resilience)

---

### Why We Invented This Technology
People lock doors and turn off stoves on autopilot, so minutes later they cannot tell today's action from yesterday's. They walk back, turn around, or carry the worry with them. No global count exists, but we assume about 1 billion adults lose around 20 seconds a day, or roughly 5.6 million hours daily. For most people the harm is mild. It is much heavier for people with checking compulsions, anxious carers, and older people who live alone, and [research on repeated checking](https://thehealingeffect.co/journal/why-cant-i-stop-checking-even-when-i-know-its-fine) suggests that rechecking makes people trust their memory less. The doubt is sometimes right: a [US patent background](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8941483) cites about 156,400 reported US home cooking fires and 410 deaths in 2010, though not all came from forgotten stoves. The best current answers are smart locks, connected stoves and phone photos. The devices cost too much for many homes, often don't suit renters or manual gas knobs, and need power or accounts, while a photo only helps if you remember to take it before the doubt starts. If nothing changes, people keep paying in time and worry, and some real hazards are still dismissed as 'just my nerves'.

### The Innovation
## Abstract
High-speed trains receive permission to run as coded current through the rails; if the code vanishes, they must stop. This design applies that rule to leaving home. A thrown deadbolt completes the power circuit of a small strike-pocket transmitter. The code then travels through the bolt, lock and key blade into a clip-on key head. If the code is still valid as the key is withdrawn, a watch-type display freezes, for example, "LOCKED · STOVE OFF · TU 08:14". Every break produces a blank. The user simply locks up as usual, then carries one dated, unchanging answer. It needs no phone, app, subscription or lock replacement.

## Background & Prior Work
Keys that remember turning are known: [US6575005B1](https://patents.google.com/patent/US6575005B1/en) uses a slider on the key, and [US20090201151A1](https://patents.google.com/patent/US20090201151A1/en) stores the last lock or unlock action. [US9057209B2](https://patents.google.com/patent/US9057209) senses deadbolt status from the key. [US20100313612A1](https://patents.google.com/patent/US20100313612) uses a strike switch and handheld receiver. Eaton's discontinued Home Heartbeat [stored house status on a fob at departure](https://www.safetyonline.com/doc/home-heartbeat-by-eaton-a-wireless-home-aware-0001). None of the excerpts reviewed describes the bolt and lock carrying the proof into the key.

Today people go back, take a photo, or buy a smart lock plus a stove monitor. Against that last option, the expected margin is about one-fifth of the purchase cost (roughly $30–40 versus $200 or more, both estimates), with no phone and nothing to remember.

## Competitive Landscape & Strategic Edge
Smart-lock makers sell remote control, and stove-monitor makers sell automatic shutoff. Both answer this small doubt with live status, accounts and alerts. Live status also invites another look, because it could always have changed. Key-turn indicators are cheap, but turning a key does not prove that a bolt entered a frame, and they ignore the stove. The blind spot is the moment of key withdrawal: the key is already in the hand, touching the lock, at the exact time proof is needed. Using the lock's own metal as the wire ties proof to that door, that bolt and that departure, while leaving the existing lock untouched.

## Core Concept
**Principle.** Railway track circuits are fail-safe because "clear" requires energy to arrive, while faults look like danger. Here the bolt is the missing piece of rail. The system has three parts: a strike node, a key head and a stove loop. Each can only contribute positive proof; silence never means safe.

**Strike node.** Two sprung, wiping nickel-silver contacts sit in the strike pocket, insulated from each other and the strike plate. They are placed so that the bolt bridges them only after at least 75% of its throw (about 19 mm of a 25 mm deadbolt). The battery supply runs from contact A, *through the bolt*, to contact B, so without a bolt the node has no power. A flat pod on the inner jamb holds a CR2450 cell, a 2.4 GHz microcontroller and non-volatile memory. A flex tail connects it to the contacts. The bolt becomes the circuit's common rail, and the node drives a roughly 100 cm² foil under the pod's adhesive cover at 125 kHz, 3 V peak-to-peak, relative to that rail. This places a small alternating voltage on the bolt, lock body, cylinder and key blade.

**Code.** On each throw the node increments a stored counter and transmits for 20 s, then sleeps. Each 64-bit frame contains an 8-bit preamble, 16-bit door ID, 16-bit counter, 8-bit status and 16-bit CRC. At 4 kbit/s a frame lasts 16 ms and repeats every 25 ms. The status byte always includes "bolt". It includes "stove off" only if an authenticated stove beacon less than 2 s old has been received.

**Key head.** A clip-on cover fits the existing key. It contains a low-power 125 kHz receiver connected between the blade and an insulated finger electrode, a clock, a CR1632 cell, a beeper and a segmented LCD. The holder's body supplies the capacitive return path. A recessed ring around the blade is pressed by the cylinder face at full insertion. The control rule is:

1. Ring pressed: record whether the display was blank, then blank it immediately.
2. Receive while pressed. Require the enrolled door ID, a valid CRC, amplitude above threshold and two consecutive frames.
3. Accept only a counter newer than the last one stored, or the same counter within its 20 s transmission.
4. Ring released: if the second valid frame ended no more than 150 ms earlier, freeze the proven items with weekday and time. Otherwise stay blank.
5. If the display was blank at insertion and either proof is missing at withdrawal, beep twice. A display that was stamped at insertion indicates unlocking, so no beep sounds.
6. Erase the stamp after six days, so a weekday cannot repeat.

The reset does not depend on the node working. An LCD is chosen over electronic paper because it loses its image without power: a dead battery shows nothing, never an old "safe". Turning the key back before withdrawal breaks the bolt circuit and also leaves a blank.

**Stove loop.** A clamp-on collar holds a small high-temperature magnet on each knob. A thin backing ring holds a sealed reed switch that closes only within about ±5° of OFF. The switches are wired in series, each bypassed by a different resistor (10, 20, 40, 80 and 160 kΩ), with a 22 kΩ end resistor. All-OFF therefore reads 22 kΩ ±5%. A cut wire, short circuit or turned knob reads outside that band. A node powered by two AA cells, mounted away from heat, checks the loop and sends an authenticated, counter-stamped beacon every 250 ms *only* when all knobs are OFF. It never sends "on"; it simply goes silent.

**Signal estimate.** Assume 5 pF from foil to surroundings and 20 pF from the lock to surroundings on a timber door. The lock voltage is then 3 × 5/(5+20) ≈ 0.6 V, leaving roughly 0.5 V at the receiver. With the bolt retracted 20 mm, a 2.5 cm² bolt face has only about 0.11 pF of coupling, giving about 16 mV even if debris shorts the contacts and powers the node. A 50 mV threshold separates the cases. A false door proof therefore needs more than a shorted contact.

**Metal-door embodiment.** A steel door may join its frame electrically through the hinges, defeating the conducted path. Here the bolt still powers the node, but the same frame is sent by short-range 2.4 GHz radio to a key-head variant that listens only while its ring is pressed. This version loses the second, conduction-based proof and should be labelled accordingly.

**What the user experiences.** Lock, withdraw, leave. Two beeps mean something is unproven while the person is still at the door. Later, one glance gives a dated departure record. There is no refresh button, live feed or history.

## Physics & Logical Feasibility
The conducted link is ordinary capacitive coupling, related to published intrabody communication. The 5 pF path has an impedance of about 255 kΩ at 125 kHz, limiting current to roughly 12 µA peak-to-peak at 3 V, far below perception. Cylinder-to-plug capacitance carries the signal even through poor metal contact.

Estimated strike-node use is 0.16 mAh/day at ten throws, or about ten years from 600 mAh before ageing. The stove beacon averages about 60 µA, or four to five years from AA cells. A 2 µA key head could run for about five years.

The critical assumptions are clean bolt contact, adequate body return and at least 60 ms of key dwell after the throw. Stove proof may need up to about 0.5 s. Gripping a metal handle at withdrawal can weaken the signal; the result is a blank and beeps, not false proof.

## Implementation Readiness & Key Constraints
All components exist: low-frequency wake-up receivers, watch LCDs, coin cells, reed switches and Bluetooth-class microcontrollers. First, build a bench door and measure received voltage across timber, composite and uPVC doors, with dry, gloved and handle-gripping users. Next, tune the foil area and threshold, then test bolt wear, lubricant, paint, condensation and debris. Finally, run household trials that count blanks, false proofs and rechecks separately. A two-to-five-year path to certified products is plausible.

The main dependencies are strike-pocket depth, key-head shapes and knob clearance. Installation requires fitting the strike contacts, placing the pod, clamping the knob collars and enrolling each key. Acceptance testing must turn every knob individually and attempt locking with the door ajar. No gas pipe, burner valve or mains wiring is opened.

## Utility & Purpose
The design addresses the everyday doubt that follows habitual locking and cooking. At the stated scale, 1 billion adults losing 20 seconds daily equals about 5.6 million hours. It helps commuters, older adults, carers, renters who can fit reversible parts, and people without smartphones or home internet. The answer describes departure, not the present: "this bolt was in its frame and these knobs were at OFF at 08:14." That narrower claim can be proven offline and does not change with another look. The beeps also let people correct an unlit but open burner, or a missed bolt, before leaving. How much rechecking it removes must be measured.

## Potential Applications & Impact
The same bolt-powered, bolt-conducted link could serve medicine cabinets, garden gates, chemical stores, workshop cages and shared community buildings. Researchers could use it to study whether event evidence at departure reduces checking better than live monitoring. Retrofitted loops could add water taps, irons or space heaters, provided each source sends only positive proof.

The wider significance is a design pattern called *departure proof*: physical state is conducted into something a person already carries, stamped once and allowed to fail only towards "unknown". This could shift some home technology away from continuous surveillance and notifications. In transport, a similar passive handover could give maintenance staff dated proof that a hatch was latched, though safety-critical use would require separate certification.

## Market/Adoption Feasibility (If Applicable)
Estimated volume component costs are $4 for the key head, $3 for the strike node and $4 for a five-knob stove loop, or $11 total. A $30–40 retail kit appears plausible, with extra key heads near $10; quotations are needed. A door-only kit lowers the entry price. Lock and key makers, hardware shops, housing associations and insurers are natural channels. Barriers include varied strike pockets, users who enter by keypad or garage, and touch-control cooktops, which need a different OFF sensor. No cloud service means no recurring server cost or subscription. Published templates for common strikes, keys and knobs would let local workshops make and repair parts.

## Risk & Counterarguments
The stamp is not live: someone may later unlock the door or light the stove. If another person lets the user in, an earlier stamp remains, so its time must be read. A knob can slip on its shaft, a gas valve can leak at OFF, a reed can stick closed, or a dislodged magnet can cling near its switch. Clamped magnets and periodic knob tests reduce but do not eliminate these risks. "Never false" is therefore a design target requiring fault testing, not a proven result. The kit does not replace gas or smoke alarms. People with obsessive-compulsive disorder should involve a clinician, since any reassurance object could become a ritual. Radio, battery-ingestion, heat and fire-door rules need review.

## Open Questions & Future Research Directions
How strongly do metal handles, wet weather, gloves and multipoint locks reduce the conducted signal? Can an outward-facing reference electrode replace the finger contact? What dwell time do real users allow after throwing a bolt, and does the 250 ms stove beacon always fit within it? Can a second reed with opposite logic detect stuck switches cheaply? Trials should compare the frozen stamp, a live phone status and no aid, measuring return trips, repeated glances and confidence. Further work should develop conductive separation for steel doors, tactile displays for blind users, and an automatic way to void old stamps when another household member opens the door.

## Novelty Threshold Justification
**Medium Novelty.** Strike sensors, state-remembering keys and departure-status fobs already exist. Key-to-cylinder electrical contacts are also known ([CA1303868C](https://patents.google.com/patent/CA1303868C/en)). The closest combination is US20100313612A1 with US20090201151A1. New relative to the material found are: (1) a transmitter whose supply passes through the thrown bolt; (2) that bolt and lock conducting the coded proof into the key; and (3) insertion-triggered erasure followed by acceptance only if code persists until withdrawal. The stove condition travels in the same code. Conduction is not merely a substitute for radio: it independently checks bolt contact and ties proof to the lock holding the key. Only search excerpts were reviewed, so this is not a legal clearance.

## References & Prior Art Checks
From recall, not searched:
- Zimmerman, "Personal Area Networks: Near-field Intrabody Communication," *IBM Systems Journal*, 1996.
- van den Hout and Kindt, "Repeated Checking Causes Memory Distrust," *Behaviour Research and Therapy*, 2003.
- TVM-430 coded track-circuit cab signalling, French high-speed rail.

**Prior art searched:**
1. Query: `patent key head indicator remembers whether door was locked, displays locked state and time after key removed, mechanical lock key cover "ChecKEY"`
   - Used: [US6575005B1](https://patents.google.com/patent/US6575005B1/en), [US20090201151A1](https://patents.google.com/patent/US20090201151A1/en), [US9057209B2](https://patents.google.com/patent/US9057209)
2. Query: `patent electrical signal conducted through deadbolt bolt contacting strike plate through lock cylinder into key, capacitive body-coupled, confirm door locked status`
   - Used: [US20100313612A1](https://patents.google.com/patent/US20100313612), [CA1303868C](https://patents.google.com/patent/CA1303868C/en)
3. Query: `Eaton Home Heartbeat "Home Key" fob last status when leaving home door lock stove off sensor departure reminder key fob patent`
   - Used: [Safety Online announcement](https://www.safetyonline.com/doc/home-heartbeat-by-eaton-a-wireless-home-aware-0001), [Kolinahr postmortem](https://www.kolinahr.com/the-home-heartbeat-by-eaton-post-mortem/) (discontinuation)

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/deadbolt-track-circuit-that-stamps-locked-door-and-stove-off-proof-into-a-house-key)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-deadbolt-track-circuit-that-stamps-locked-door-and-stove-off-proof-into-a-house-key)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-deadbolt-track-circuit-that-stamps-locked-door-and-stove-off-proof-into-a-house-key)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Deadbolt-Track-Circuit-That-Stamps-Locked-Door-and-Stove-Off-Proof-into-a-House-Key.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Deadbolt-Track-Circuit-That-Stamps-Locked-Door-and-Stove-Off-Proof-int.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Deadbolt-Track-Circuit-That-Stamps-Locked-Door-and-Stove-Off-Proof-i.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/6tIHuoBkpbsH-vin0t7QxnTV_xelIhaZlTWKSqD-R7g)
- [View Implementation Guide on Arweave](https://arweave.net/PSkbleIYmx7GZ5A3WHMU-vm9THSWUhwr_TW_Offcg6o)

**Suggested Citation:**
> Unpatentable.org (2026). *Deadbolt Track Circuit That Stamps Locked Door and Stove-Off Proof into a House Key.* Defensive Publication Series.
> https://unpatentable.org/innovation/deadbolt-track-circuit-that-stamps-locked-door-and-stove-off-proof-into-a-house-key

---

```json
{
  "domain": "Social & Organizational Systems",
  "subdomain": "Psychological Resilience",
  "published": "2026-12-27",
  "arweave_main_tx": "6tIHuoBkpbsH-vin0t7QxnTV_xelIhaZlTWKSqD-R7g",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "PSkbleIYmx7GZ5A3WHMU-vm9THSWUhwr_TW_Offcg6o",
  "value_unlocked": "$1.5B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
