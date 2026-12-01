# Darner Core X140: running progress log

The X140 is a jet-powered VTOL aircraft: two small turbojets with steerable nozzles plus folding electric lift rotors, so it can take off and land vertically and then fly fast on its wing. Alongside it we are building a hover test rig that flies the same flight computer and the same jets before the full aircraft does.

This file is updated once a day. Newest day first. Everything in it is safe to quote in public posts.

## For the posting bot
- Pick ONE story from the newest day for the daily post. Prefer a line under "Tweet hooks".
- If the newest day is quiet, pick something from "Story so far" that hasn't been posted yet.
- Don't repeat a hook that has already been posted (see "Hooks used").
- Don't invent numbers, dates or claims that aren't written here. Sim results are sim results, not flights.
- If a day has a **Media** list, attach the picture or video that matches the story you picked (download the linked file). Each line says what it shows. Media is optional: a text-only post is fine.

---

## 1 Dec 2026

**Milestones**
- Flight simulation, crosswinds: two sim landings were flown with the wind straight across the pad, one from each side, and both ended upright on the pad. With the wind from the right the X140 spent about a fifth less time in the hover than in the same wind a day earlier (sim results, not real flights).
- Flight simulation, the slowest gusty landing: when a headwind gust peaks just as the X140 pulls up into the hover, it used to run slightly past the pad and walk back. It now hands over to the landing with the lean the wind actually needs, so it no longer overshoots the pad. That took about a tenth off the hover time per flight in that case (sim results).
- Flight simulation, late hover hand-over: when the hover takes over a little late, the nose can briefly lean back past the brake's limit. The flight computer used to give up on the brake there and drift past the pad. Now it rides out a moment like that, and the landing hover in that case came down by about a quarter (sim results).
- Flight simulation, the slow-down before landing: the nose is now flown by the X140's own pitch law, worked out from its aerodynamic tables, instead of the autopilot's generic wing-flight loop. We found the need the hard way: on a trial aerodynamic model the generic loop could not keep up and the aircraft flew into the ground short of the pad (in the sim, thankfully). With its own law the nose now follows almost exactly what is asked, on the main model as well.
- Flight simulation, softer last metre: two kinds of touchdown that were just a little firm were traced and fixed. In four test landings (calm air, gusts, wind on the nose and a late hand-over) every touchdown met our softness bar, with hover times unchanged (sim results).
- Testing the tests: every change to the flight code first passes a bench of automated checks, and the bench itself is tested by planting deliberate faults in the code. In the latest round twenty deliberate faults were planted and every one was caught.
- CFD, a mesh check that mattered: a case with much finer cells along the wing's leading edge was solved and accepted. It gave noticeably more lift and less drag than the same case on the earlier mesh, so the earlier wing-flight cases are being re-solved on the finer leading edge before any of them goes into the flight model. Better to find that now than after a re-fit.
- Sim viewer: two new frames from the 3D replay of a calm-air sim flight show the X140 on its wing, a first for our 3D frames: level cruise, and a banked turn back toward the pad (see Media).

**What's next**
- Steady the short stop over the pad after the landing pull-up, which still swings back and forth a little before it settles. That is the next piece of hover time to cut.
- Fly the rest of the wind series in the sim: wind from behind, at an angle, and on the nose.
- Re-fit the flight model's lift and drag once the CFD cases on the finer leading edge are in.

**Tweet hooks**
- "Wind straight across the pad, in the sim: the X140 landed upright on the pad, with about a fifth less hover time than in the same wind a day earlier."
- "Testing the tests: we planted twenty deliberate faults in the X140's flight code. The bench caught every one."
- "A finer CFD mesh along the wing's leading edge changed the answer. So we re-solve before we trust it. Check the mesh, then the numbers."
- "On the wing at last, in the 3D replay of a sim flight: level cruise and a banked turn, rotors folded and legs tucked away."
- "It flew into the ground short of the pad, in the sim, thankfully. Cause found: a generic autopilot loop. The X140 now flies its slow-down on its own pitch law."

**Media**
- Screenshot: Cruising on the wing in a sim flight: the X140 flies level on its two jets, with its lift rotors folded and its legs tucked away. Full frame from the 3D replay with every read-out showing (https://raw.githubusercontent.com/GuzziThorr/X140-Progress/main/media/2026-12-01/sim-3d-cruise-on-the-wing-full.jpg)
- Screenshot: A banked turn on the wing in a sim flight: the X140 leans into the turn and shows the top of its wing as it heads back toward its pad, lift rotors folded and legs tucked away. Full frame from the 3D replay with every read-out showing (https://raw.githubusercontent.com/GuzziThorr/X140-Progress/main/media/2026-12-01/sim-3d-banked-turn-full.jpg)

---

## 29 Nov 2026

**Milestones**
- Less time in the hover: hovering on jets and rotors is the thirstiest part of any flight, so the X140 should spend as little time there as it can. In one day of sim work the time it spends hovering per flight, take-off and landing together, came down by about an eighth in calm air, with touchdowns just as soft (sim results, not real flights).
- Flight simulation, take-off: the X140 now starts leaning forward almost as soon as it leaves the pad and brings its jets to full earlier in the lean. That took nearly a fifth off the hover part of the take-off (sim results).
- Flight simulation, landing: the descent now begins while the aircraft is still slowing down over the pad, instead of stopping first and coming down afterwards, so it arrives over the pad low and already sinking. That is about a tenth less time in the landing hover in calm air (sim results).
- Flight simulation, crosswinds: in the last seconds of its approach the X140 now sets itself up slightly upwind. When it then slows down and the wind pushes it sideways, it ends up over the pad instead of downwind of it. In a gusty crosswind that removed a wait of a couple of seconds over the pad (sim results).
- Flight simulation, smoother rotors: when a gust made the pull-up climb, the lift rotors used to jump as the hover controller took over. They now come in with one small step. Rotor smoothness is one of our pass criteria.
- Flight simulation, gusts: eleven gusty sim landings were compared with calm ones to find where the extra seconds go. Most of it is height still left when the stop over the pad ends. The first fix flew today: the X140 now comes down faster while it is still high and still slowing. It flew five times with no alarms and gained about half a second in the kind of gust it was aimed at, with calm-air landings unchanged (sim results).
- Flight simulation, wind from every side: landings were flown in the sim with the wind from the side and from behind as well as on the nose. With a tailwind the X140 now brakes harder into the hover. Two more tip-overs after soft touchdowns in gusty crosswinds were traced and cured: the lift rotors now carry the last metres so the jets are no longer pushing at touchdown, and the lean the flight computer may ask for shrinks over the last metre. Dozens of sim landings since, no tip-overs.
- Engine out, in the sim: for the first time the whole engine-out rule was flown from start to finish in one sim flight. One jet was shut down in cruise. The X140 flew on with the other, circled to burn off fuel, then landed on one jet with a soft, upright touchdown. On one jet it cannot brake level into a hover, so it trades its speed for height in a steep climbing pull-up and then comes straight down, setting down where it stops. It took three attempts in the sim: a model of the aircraft's sideways motion found the cause of the failures, and the cure was to let the working jet's nozzle steady the yaw through the pull-up (calm-air sim results, not real flights; windy cases are still to fly).
- CFD: the campaign has moved to a finer mesh that resolves the thin layer of air right next to the skin. Four cases at different nose-up angles in wing flight are finished and accepted, each with several million cells, and a first quick look at a very steep angle is in as a design check.
- In progress, CFD: the next, steeper case is solving now. The accepted cases will be used to re-fit the lift and drag in the flight model.
- Sim viewer: sim flights are flown in the cloud at all hours. The good ones now replay by themselves in a 3D viewer, one after the other, so none of them plays to an empty room. Three frames from the replay of a gusty-wind flight are in the Media list: the take-off lean, the landing pull-up, and a moment before touchdown.

**What's next**
- Cut more hover time out of gusty landings. The next fix is for the slowest kind, where the X140 runs slightly past the pad and has to come back to it.
- Re-fit the flight model's lift and drag from the accepted CFD cases, then check the landing against the new numbers in the sim.
- Keep the steeper CFD cases solving, including legs-down cases for the take-off and landing.
- Hover rig: finish the wiring layout and keep printing and fitting parts.

**Tweet hooks**
- "Hovering is the thirstiest part of a jet VTOL flight. In one day of sim work we cut the X140's hover time per flight by about an eighth."
- "Lean forward sooner, come down sooner. Small changes at both ends of the flight, and less time in the hover (sim results)."
- "Engine out in cruise, in the sim: the X140 flew on with one jet, burned off fuel, then landed on one. It took three tries to get there."
- "Crosswind landing: the X140 now sets up slightly upwind before it slows down, so the wind carries it onto the pad instead of past it (sim)."
- "Four CFD cases on a finer mesh, several million cells each, all accepted. Next: re-fit the flight model from them."
- "One moment before touchdown in a gusty-wind sim landing: the X140 standing nose-up over the pad on its jets and rotors. Our sim flights now replay in 3D."

**Media**
- Chart: One X140 flight in the sim, seen from the side: the take-off from the pad until it flies on its wing, and the landing with its pull-up and touchdown. Calm air, sim result (https://raw.githubusercontent.com/GuzziThorr/X140-Progress/main/media/2026-11-29/sim-take-off-and-landing-side-view.jpg)
- Chart: The engine-out landing in the sim, seen from the side: with one jet shut down the X140 trades its speed for height in a steep pull-up, then comes straight down. Calm air, sim result (https://raw.githubusercontent.com/GuzziThorr/X140-Progress/main/media/2026-11-29/sim-engine-out-landing-side-view.jpg)
- Screenshot: CFD on the finer mesh: pressure over the X140's skin in wing flight at a nose-up angle. Blue is suction, red is pressure (https://raw.githubusercontent.com/GuzziThorr/X140-Progress/main/media/2026-11-29/cfd-surface-pressure-nose-up.jpg)
- Screenshot: A moment before touchdown in a gusty-wind sim landing: the X140 stands nose-up just above the pad on its jets and lift rotors. Frame from the 3D replay of a sim flight, read-outs blurred (https://raw.githubusercontent.com/GuzziThorr/X140-Progress/main/media/2026-11-29/sim-3d-before-touchdown.jpg)
- Screenshot: The landing pull-up in the same sim flight: nose high and legs down, with the lift rotors running again as the X140 sheds its speed before the pad. Frame from the 3D replay, read-outs blurred (https://raw.githubusercontent.com/GuzziThorr/X140-Progress/main/media/2026-11-29/sim-3d-landing-pull-up.jpg)
- Screenshot: The take-off lean in the same sim flight: moments after leaving the pad the X140 is already leaning forward and accelerating on its jets and lift rotors. Frame from the 3D replay, read-outs blurred (https://raw.githubusercontent.com/GuzziThorr/X140-Progress/main/media/2026-11-29/sim-3d-take-off-lean.jpg)

---

## 28 Nov 2026

**Milestones**
- Hover rig design locked in: the rig now stands on four identical legs that share one printed knee part, carries two fuel bottles side by side, and has a battery mount made of two mirrored halves clamped round the backbone. The jet mounts were strengthened with through-bolts and thrust blocks, and the telemetry radio has its antenna in place. A new check walks the assembly order and confirms every bolt can be reached with a tool.
- In progress, hover rig wiring: every wire on the rig is routed automatically around the frame. The latest pass re-routed the radio leads, tidied the battery bay, and moved the jet electronics on their shelf so no plug sits on top of another part.
- Flight simulation, a big day for landings: more than twenty refinements to the landing logic were flown in the sim, in calm air and in gusts (sim results, not real flights). The braking curve into the hover now accounts for drag, which stopped a back-and-forth swing in calm air. The aircraft now holds over the pad while it settles sideways, and the last metres of descent wait for the lift rotors to catch up, for softer touchdowns.
- Flight simulation, no more sliding: small slides across the pad at touchdown were cut to a fraction of what they were by smoothing how the flight computer steers in the final seconds (sim results).
- Flight simulation, the on-the-pad fix flew: yesterday's fix for the tip-over after touchdown was flown in calm air and in gusts, with no tip-overs (sim results).
- Flight simulation, crosswinds: a sideways swing just after the flare in a crosswind is now capped, so the X140 can't lean too far once the wing stops flying (in the sim, flights under way).

**What's next**
- Keep flying crosswind landings in the sim and shave more seconds off the hover at the end of each flight.
- Finish the hover rig wiring pass and keep printing and fitting parts.
- Keep the CFD cases running and feed the results into the flight tables.

**Tweet hooks**
- "Twenty-plus landing tweaks in one day, every one flown in the sim. Softer, straighter, less time hovering."
- "Yesterday it tipped over on the pad in the sim. Today the fix flew in calm air and gusts: no tip-overs."
- "Touchdown slides on the pad, cut to a fraction. Small details make a landing feel locked in."
- "The hover rig design is locked: four identical legs, two fuel bottles side by side, and every bolt reachable with a tool."
- "Every wire on the hover rig is routed automatically around the frame. No guessing at the bench."

---

## 27 Nov 2026

**Milestones**
- Air data nose: the X140 is getting a "smart nose" that measures its own airspeed and angle to the airflow from a set of small flush pressure ports, with no pitot tube sticking out. A normal pitot reads poorly when the aircraft is pitched up steeply, which is exactly how it flies through its transitions between hover and wing flight. The firmware that reads the sensors, solves for the airflow and sends it to the flight computer is written, along with a bench test that checks how much the sensors drift against each other before the nose is built.
- In progress, air data: the solver is being tuned for the X140's slender nose shape, and the port layout will be fitted to our CFD results.
- Thrust vectoring: the hover rig will fly its jets with their standard exhaust for now; the lobed exhaust mixer becomes a later swap. The nozzle servos now bolt in with stronger screws into threaded inserts, and a full sweep of the nozzle's motion against the rig frame found zero clashes.
- Flight simulation, landings: more sim landings in calm air and in gusts with the new landing logic, and the descent onto the pad was reshaped so the last metres are slower and softer (sim results, not real flights).
- Flight simulation, a catch on the pad: in one calm sim landing the X140 touched down softly but then tipped over on the pad. The cause was found: after touchdown the flight computer kept steering the jet nozzles, and on the ground that pushed the whole aircraft along. Now, once it's down, the nozzles centre and the jets drop straight to idle (a sim result, not a real flight).

**What's next**
- Fly the on-the-pad fix in the sim, in calm air and in gusts.
- Build the air data firmware for real hardware and run the sensor drift bench test.
- Keep printing and fitting the hover rig's parts.

**Tweet hooks**
- "No pitot tube: the X140 will read its airspeed from tiny flush pressure ports in its nose."
- "A pitot gets confused when you fly nose-high. Our transitions are all nose-high. So we're building a smarter nose."
- "Soft touchdown, then it tipped over on the pad. In the sim, thankfully. Cause found, fix in: the nozzles now centre the moment it's down."
- "Simple first: the hover rig flies its jets with standard exhausts. The exhaust mixer comes later."
- "Every position of the swivelling nozzle checked against the rig frame: zero clashes."

---

## 26 Nov 2026

**Milestones**
- More payload: the X140's maximum take-off weight has been raised. It is now set by all engines working together, which frees up room for a useful payload with a full fuel load. Our jet-loss rules cover the heavier case: lose a jet during take-off and it lands straight away; lose one in wing flight and it cruises home on the other.
- Landing gear: the folding legs were re-tuned for the heavier take-off weight. The scissor arms that brace each leg now attach further down, which spreads the landing load better, and the shock absorbers get a longer stroke for softer touchdowns. The gear still folds away cleanly behind its covers.
- In progress, 3D printing: the hover rig's printed parts now have their own print pipeline, with every part laid out and checked on the print bed. The first three print plates are ready for review.
- In progress, CFD: we've set up our own CFD workflow for the X140, building each simulation straight from the design tool's model, rotors and jet plumes included.
- In progress, flight computer: the on-board flight script has grown as the transitions got smarter, so the flight-computer setup now sizes its script memory to fit automatically.
- CFD: the CFD campaign on the X140 has started. Dozens of cases are queued, each with over a million cells, running around the clock on our own workstation in open-source OpenFOAM. The cases the flight controller needs most go first.
- CFD, first run: the first CFD run exposed a model-pose error (the landing-leg slot covers had been left open). It has been fixed and the case is re-running, so there is no result to quote yet.
- Flight simulation, new landing law: the redesigned landing logic flew for the first time in the sim. The X140 set down about a hand's width from the centre of the pad, and it kept a safe height through the pull-up into the hover instead of dipping toward the ground (a sim result, not a real flight). Two faults that would have spoiled the pull-up were caught by our model before the flight.
- Airframe shape: a shallow dip along the top of the body's centreline was filled in for a cleaner upper surface, and the design was re-released with it.
- Hover rig, checks: every 3D-printed part on the rig went through a strength check and an assembly check, to make sure each bolt can actually be reached with a tool. The jet mounts were also cleared against the full swing of the swivelling nozzles.
- Hover rig, printing: the rig's parts are now printing.

**What's next**
- Keep printing the hover rig's parts and start fitting them to the carbon tubes.
- Work through the next CFD cases at steeper angles of attack, and compare the results with our design tool.
- Fly the new landing law in wind and at heavier weights in the sim.

**Tweet hooks**
- "Up close with the hover rig: jets in printed mounts, nozzle servos tucked ahead of the heat, rotors on cone mounts. All of it is printing now."
- "The hover rig is printing. Every part was checked for strength, and for whether you can actually get a tool on each bolt."
- "New landing logic, first sim flight: the X140 touched down a hand's width from the centre of the pad."
- "Our model caught two landing faults before the sim flight did. That's the point of having one."
- "First CFD run, first catch: the model had its landing-leg covers open. Fixed and re-running. Checking the setup is part of the job."
- "Dozens of CFD cases queued, a million-plus cells each, running day and night on our own workstation."
- "More lift, more payload: the X140's take-off weight limit just went up, with all engines working together."
- "Softer landings: the X140's folding legs got re-braced and longer-travel shock absorbers."
- "From CAD to the print bed: the hover rig's first 3D print plates are laid out and checked."
- "Our own CFD pipeline for the X140, built straight from the design model, rotors and jet plumes included."

**Media**
- Render: Hover rig close-up: one of the jets bolted into its 3D-printed mount (https://raw.githubusercontent.com/GuzziThorr/X140-Progress/main/media/2026-11-26/hover-rig-close-up-one-of-the-jets-bolted-into-its.jpg)
- Render: Hover rig close-up: a lift rotor on its cone-shaped printed motor mount, with the folding blades (https://raw.githubusercontent.com/GuzziThorr/X140-Progress/main/media/2026-11-26/hover-rig-close-up-a-lift-rotor-on-its-cone-shaped.jpg)
- Render: Hover rig close-up: the servos that steer the swivelling jet nozzles, seated in ribbed printed brackets ahead of the heat (https://raw.githubusercontent.com/GuzziThorr/X140-Progress/main/media/2026-11-26/hover-rig-close-up-the-servos-that-steer-the-swive.jpg)
- Render: Hover rig close-up: the spine carrying the fuel bottle, flight computer and wiring (https://raw.githubusercontent.com/GuzziThorr/X140-Progress/main/media/2026-11-26/hover-rig-close-up-the-spine-carrying-the-fuel-bot.jpg)

---

## 25 Nov 2026

**Milestones**
- Design audit: a full review of the aircraft design led to a round of fixes. The frame structure is now counted properly in the weight estimate, the X-shaped tail panels grew a little and lean out further for more stability, and the wing tips got a thicker section so the tips keep flying after the inner wing near the stall, which keeps the ailerons working.
- Cruise trim: the wing gained a gentle reflex at its trailing edge and the electronics moved further back, so the aircraft trims cleanly in fast wing flight.
- Aerodynamics: the aero solver calibration was refined, and the stall behaviour now flows straight from the design tool into the flight model the simulator uses.
- Lift rotors: the rotor power in the flight model now comes from our own rotor bench measurements instead of estimates.
- Thrust vectoring: the hardware for the swivelling nozzles has been ordered. The CAD now matches it exactly: stainless steel pushrods, a stainless sheet nozzle that opens slightly at its exit to pull in cooling air, and every screw and washer placed. A sweep through every pitch and yaw position found zero clashes. We also designed the tooling to form the nozzles in the workshop.
- Engine test bench: the twin-jet test bench can now be driven from the same laptop dashboard we use for flight.
- Flight simulation: the X140 is now landing cleanly in the sim through the full approach, flare and hand-over to hover, including in a steady headwind (sim results, not real flights).
- Website: darner.tech has a refreshed model in a carbon finish, and its spec sheet is updated from the latest aero solve, with endurance and range estimated for cruising on a single jet.
- Flight simulation, approaches and landings: more approach and landing runs in the sim, working toward lower, quicker transitions and approaches.
- Flight simulation, jet failure in the hover: we cut one jet in a heavy hover close to the ground. The X140 came down on the other jet and the rotors and touched down gently and nearly level. A follow-up glitch on the pad, where the rotors spun back up after touchdown, was found and fixed (sim results, not real flights).
- Hover rig: we've started finalising the hover test rig we're going to build, the stand-in that will fly the real jets, rotors and flight computer before the full aircraft does.

**About the hover rig**
- What we're trying to achieve: prove that the X140 can lift off, hover, move around and land on real jets and rotors, controlled by our own flight software, and that it stays safe when something goes wrong, like losing a jet. Every real-world lesson goes back into the full aircraft before it flies.
- What it is: a stand-in for the X140 that flies the real hardware before the full aircraft does. It carries the same two jets with their swivelling nozzles, the same lift rotors and motors, the same flight computer running the same software we fly in the simulator, and the same wiring.
- Why build it: so we can prove the hover on real engines, safely and step by step: first hovering and moving steadily, then spins and landings, then losing a jet on purpose. Only once that's solid do we add the wings and try transitions to wing flight.
- How it's built: a single carbon-fibre spine runs up the middle as the backbone, with 3D-printed carbon-filled joints. One arm each side carries a lift rotor, and two legs per arm reach down to a wide, stable stance, each ending in a gas-strut shock absorber on a round foot. The jets sit low in the middle on printed mounts, the fuel bottle and batteries sit where the aircraft carries its own, and the flight computer rides on top.
- Centre of mass: the rig is balanced so its centre of mass sits right on the line where the jets and rotors push, within a few millimetres, with the fuel tank full and with it empty. Get that wrong and the flight computer spends its effort holding the rig level instead of flying it. We fix balance in the design itself, by where the fuel, batteries and electronics sit, never by asking the software to fight an off-centre load.
- Built to behave like the aircraft: its weight and balance are matched to the X140's, so what the flight computer learns on the rig carries straight over.
- How it's flown: from a laptop ground station over a long-range telemetry radio. If a jet fails, the rig is programmed to land right where it is.

**What's next**
- Fly tailwind and crosswind landings in the sim.
- Build and fit the vectoring nozzles once the hardware arrives.
- Run both jets together on the test bench through a hover-style profile.

**Tweet hooks**
- "Lose a jet in the hover? In the sim the X140 sets down on the other one, gently and level."
- "Finalising the hover rig: the frame that will lift our real jets and flight computer before the X140 ever flies."
- "Meet the hover rig: four legs, two jets, two lift rotors and the flight computer on top. Next stop, the workshop."
- "Parts are on order: the X140's swivelling jet nozzles are going from CAD to metal."
- "Landing in the wind: the X140 flew a clean sim approach into a steady headwind and set down on the pad."
- "A full design audit, a round of fixes: bigger tail, smarter wing tips, and a cleaner trim for fast cruise."
- "Real numbers in, guesses out: the lift rotors in our flight model now run on our own bench data."
- "Fresh carbon look on darner.tech, plus updated estimates for endurance and range on a single jet: https://darner.tech"

**Media**
- Render: The X140 hover test rig we're about to build, standing on its four legs: twin jets in the middle, lift rotors on the arms, and the flight computer up top (https://raw.githubusercontent.com/GuzziThorr/X140-Progress/main/media/2026-11-25/the-x140-hover-test-rig-we-re-about-to-build-stand.jpg)

---

## 24 Nov 2026

**Milestones**
- Thrust vectoring: the swivelling nozzle is now its own complete sub-assembly in CAD, with one pitch servo and one yaw servo per jet. A sweep through every pitch and yaw combination found no clashes. It is a review copy, waiting on final sign-off.
- Aero covers: the streamlined cover around each nozzle now ends a little further forward, so the nozzle's rim stays clear of it even at full deflection. The aircraft got slightly lighter in the process.
- Website: the Darner website is live at https://darner.tech, with a design showcase page. The aircraft turns slowly on a studio turntable, rebuilt from the latest design and now showing the real nozzle shape.
- Flight software: the hover rig's jet-start sequence now waits in hover-hold mode with the throttle down, so the lift rotors stay at idle while the jets spool up. A fix also makes lowering the stick in hover actually bring the rig down. Both were checked in the simulator.
- In progress: a sim landing flown on the stick touched down gently and level, with the jets dropping back to idle on the ground (a sim result, not a real flight). The design tool also gained a controls panel that swings every surface and nozzle and checks for clashes.
- Flight simulator: the X140 now takes off from and lands on a simple helipad in the sim, the same pad every time.
- The sim stack: a custom build of the open-source ArduPilot autopilot (its tailsitter VTOL mode, plus our own mixer script for the jets, rotors, nozzles and control surfaces), running software-in-the-loop against a JSBSim flight-dynamics model of the aircraft and shown in FlightGear. The aircraft model, mass and aerodynamics all come from our in-house design tool, with the aero cross-checked by vortex-lattice solvers and CFD.
- Flight simulation, transitions: we replaced the autopilot's built-in tailsitter transition with our own on-board transition script, modelled on our earlier aircraft. The climb-out from hover to wing flight now flies cleanly in the sim.
- Flight simulation, approach: the landing approach now slows down level on the wing, spins the rotors back up before the flare, then pitches up and hands over to hover above the pad. Still being tuned in the sim (sim results, not real flights).
- New landing legs: four folding legs, like the hover rig's, replace the old three. Each pair pivots on the wing's rear spar, with the hinge hidden inside the airfoil. In wing flight the legs fold up into the wing, and each leg carries its own skin panel that completes the wing's surface once it's stowed. Before landing a small worm drive swings them open, and a shock absorber takes the touchdown. They're placed to stay clear of the jet exhaust.

**What's next**
- Run both jets together on the test bench through a hover-style profile.
- Fly the sim with the jets responding the way the real engines' throttle does.
- Sign off the vectoring nozzle and fit it into the main CAD assembly.

**Tweet hooks**
- "New legs for the X140: four of them, folding up into the wing in cruise, each one carrying the panel that closes the wing behind it."
- "We threw out the stock transition and wrote our own: hover to wing flight and back, the way our earlier aircraft did it."
- "Four servos, two nozzles, every pitch and yaw combination swept in CAD: zero clashes."
- "darner.tech is live. Come and see the X140 turning on its studio turntable: https://darner.tech"
- "Small trim, big clearance: we shortened the nozzle covers so the swivelling nozzles never touch them, and saved a little weight too."
- "Gentle touchdown in the sim: stick down, level landing, jets back to idle on the ground."
- "Rotors wait, jets warm up: the hover rig's start sequence keeps the lift rotors at idle until both jets are ready."
- "Cleared for take-off: the X140 on its helipad in the sim. Custom ArduPilot, JSBSim physics, FlightGear visuals."
- "The autopilot that will fly the X140 is already flying it in the sim: a custom ArduPilot build against a physics model from our own design tool."

**Media**
- Screenshot: X140 concept C standing on the helipad in the flight simulator, rotors folded, ready for a vertical take-off (https://raw.githubusercontent.com/GuzziThorr/X140-Progress/main/media/2026-11-24/x140-concept-c-standing-on-the-helipad-in-the-flig.jpg)

---

## 23 Nov 2026

**Milestones**
- Bench day: tidying the wiring and cleaning up the harness that connects the jets to the flight computer, with both jets set up on the test stand.
- The jet bench dashboard gained a control tab: timed engine runs, preflight checks, engine settings and load-cell calibration all from one screen.

**Tweet hooks**
- "Not every day is a breakthrough. Today was wiring: tidying the jet harness so the bench rig is as clean as the plan."
- "Two jets on the stand and a lot of wire to tame. Harness clean-up day on the X140."
- "Our jet bench now has a proper control panel: timed runs, preflight checks and a big red ESTOP."

**Media**
- Photo: Both jets on the bench stand during today's wiring tidy-up (https://raw.githubusercontent.com/GuzziThorr/X140-Progress/main/media/2026-11-23/both-jets-on-the-bench-stand-during-today-s-wiring.jpg)
- Screenshot: Jet bench dashboard, live view: both engines stopped and cold, ready for the next run (https://raw.githubusercontent.com/GuzziThorr/X140-Progress/main/media/2026-11-23/jet-bench-dashboard-live-view-both-engines-stopped.jpg)
- Screenshot: Jet bench dashboard, new control tab: timed runs, preflight checks and engine settings in one place (https://raw.githubusercontent.com/GuzziThorr/X140-Progress/main/media/2026-11-23/jet-bench-dashboard-new-control-tab-timed-runs-pre.jpg)
- Screenshot: Jet bench dashboard, control tab: load cell, engine log and a live activity feed (https://raw.githubusercontent.com/GuzziThorr/X140-Progress/main/media/2026-11-23/jet-bench-dashboard-control-tab-load-cell-engine-l.jpg)

---

## 22 Nov 2026

**Milestones**
- Simulation: the flight computer's own jet-handling routine now runs inside the full flight simulator. On arming it starts the left jet, then the right, talks to simulated engine controllers, and reports when both are ready. If an engine is put out in the sim, the routine picks up the flameout on its own. This is a sim result, not a real engine run.
- The new mode is switched off by default, so the existing sim flights run exactly as before until we turn it on.

**What's next**
- Fly a complete sim flight with the jet routine switched on, with takeoff waiting until both jets report ready.

**Tweet hooks**
- "The flight computer now starts its jets in the sim: left, then right, then a 'jets ready' call, all from the same routine the real hardware will run."
- "Flameout drill, simulated: put an engine out in the sim and the flight computer's jet routine notices by itself."
- "Same software, simulated engines: one more piece of the real flight computer now gets exercised before any fuel is burned."

---

## 19 Nov 2026

**Milestones**
- Simulation: a full flight in the sim using the new thrust schedule. The lift rotors spin up first, then the jets and nozzles take over, and once on the wing the nozzles hold still while the control surfaces do the steering. It finishes with an orderly return and landing. All of these are sim results, not real flights.
- Hover rig: the spine-frame hover rig design is complete in CAD, with the final vectoring nozzles, the fuel system and the wiring all mounted on the spine. Every check passed and every printed part fits on the printer bed.
- Balance: the aircraft's balance point now sits right on the line of jet thrust, with fuel tanks full or empty. We got there by moving the electronics lower in the airframe, not by asking the controller to compensate.
- Jet intake: a simple rectangular ramp intake under the belly, sized to feed both jets and the extra air the exhaust mixers draw in.
- Flight software: simulated engine controllers now let the flight computer's real jet-start routine be tested in the sim, and the flight computer firmware now builds from the same source the sim flies.
- Also in progress: the vectoring nozzle as its own sub-assembly in CAD, and a new project website.

**What's next**
- Tune the approach and landing in the sim, and keep looping the full flight until it's consistently stable.
- Finish the vectoring nozzle sub-assembly and drop it into the main CAD assembly.
- Move from the hover rig design toward printing and building it.

**Tweet hooks**
- "New flight plan in the sim: rotors lift first, jets take over, and once it's on the wing the nozzles hold still and the control surfaces fly it."
- "Balance it in the design, not in the software. The X140's centre of mass now sits right on its thrust line, full tank or empty."
- "The hover rig is designed: one carbon spine carrying the jets, nozzles, fuel and wiring. Every printed part fits on the printer bed."
- "Out with the triangle, in with the rectangle: a simple ramp intake sized to feed both jets and the air their mixers pull in."
- "Before the real jets run, the flight computer gets to start simulated ones. Same routine, no fuel burned."

---

## 18 Nov 2026

**Milestones**
- Simulation: the aircraft flew its first full circuit on the wing, rotors folded away, with transitions from hover to wing flight and back. A sim bug that was making transitions fail was found and fixed.
- Thrust vectoring: the swivelling nozzle design settled on four servos, one for pitch and one for yaw on each jet, mounted well forward of the hot section with long pushrods.
- Aero covers: each nozzle now has its own streamlined elliptical cover with a flared exit.
- Preflight: a controls sweep moves every surface and nozzle one at a time, before the jets can start. It runs from a single button on the ground-station dashboard and is proven in the simulator.
- Ground station: the laptop dashboard ran against the real flight-control software for the first time and five faults were found and fixed.
- Structure: the full concept C airframe structure is being built stage by stage in CAD.
- Exhaust mixer: a lobed mixer that replaces the stock jet exhaust cone is going to a test print to check the fit.

**Design review: what we learned**
- We put the X140 airframe through an honest review, comparing our early sizing estimates against CFD and full simulated flights. They didn't agree, and the CFD and sim results came out well short of the early promises.
- Three lessons: the airframe can't cruise efficiently enough, the jets are sized for hovering rather than for cruise, and our different models never agreed with each other.
- The conclusion is to move on from this airframe, and to take the best of it with us: the CFD pipeline, the flight simulator setup, the jet bench testing, our library of purchased parts, and the 3D-printed build process.

**What's next**
- Get the hover rig hovering and moving steadily, then add the wings, then transition to wing flight and back.
- Finish the mixer fit check and the nozzle assembly in CAD.

**Tweet hooks**
- "First full circuit on the wing in the sim, rotors folded. Hover, transition, cruise, and back to hover."
- "Four servos, two jets, one job: point the thrust exactly where we need it."
- "Before the jets ever light, every surface and nozzle gets a full sweep. One button."
- "First run of our ground station against the real flight software: five bugs found, five fixed. That's what first runs are for."
- "Printing a lobed exhaust mixer to check the fit before we commit to the real thing."
- "We ran the numbers properly, and the airframe didn't make the cut. That's what reviews are for. Keeping the tools, the test data and the build process."
- "Early estimates are optimists. CFD and simulated flights are realists. Lesson learned on the X140."
- "X140 exploring air entrainment: a printed lobed mixer in place of the stock exhaust cone. Fit check first, then the thrust stand."

**Media**
- Photo: X140 exploring air entrainment into its design. The printed lobed mixer fitted to the jet, with the stock exhaust cone it replaces beside it. (https://raw.githubusercontent.com/GuzziThorr/X140-Progress/main/media/2026-11-18/x140-exploring-air-entrainment-into-its-design-pri.jpg)

---

## Story so far (9 to 17 Nov 2026)

**17 Nov: the flight computer learns to run the jets**
- The flight computer now starts both jets itself in stages, and detects a flameout from the engine telemetry.
- A laptop ground-station dashboard came together, talking to the aircraft over long-range telemetry radios, with live battery status for both flight packs and a link-loss stop.
- Engine-out handling was refined: the rig levels its rotors once down and shuts everything off when disarmed.
- Hook: "No RC transmitter yet. The X140 hover rig is flown from a laptop dashboard over a telemetry radio."

**16 Nov: the hover rig gets its backbone**
- After comparing a many-tube truss with a simple spine, we chose the spine: one carbon backbone, a printed hub, one arm per side, and legs down to a wide stance on gas-strut feet.
- Braces were redrawn by hand in CAD from the leg clamps to the tank clamp, and the motors moved onto printed cone stand-offs.
- The frame is sized for a 200 mm drop, using as few tubes as possible, none longer than 1 m.
- Engine-out rule: lose a jet and the hover rig lands where it is. The full aircraft flies home first, burns fuel if it's heavy, then lands.
- Hook: "We had a 41-tube truss. We chose a single spine. Fewer parts, less to break."

**15 Nov: one-jet survival in the sim**
- The simulator flew hover on a single jet, and landed on one jet in hot-day and low-fuel cases.
- The swinging bell nozzle design arrived: one piece, pivoting, with the mixing inside the nozzle.
- The first hover-rig frame was sized from hover and landing loads.
- Hook: "What happens if a jet quits in the hover? We keep breaking the sim until the answer is boring."

**14 Nov: concept C**
- Concept C became the design we're building: a tube-and-node skeleton with 3D-printed joints, stressed outer wing modules, and design rules fed back from the first CAD build.
- The vectoring nozzle mechanism was approved and weighed part by part.
- The sim held position in hover and hovered on one jet.
- Hook: "Concept C: carbon tubes, printed nodes, and every lesson from the first CAD build folded back into the design tool."

**13 Nov: first full CAD build and first sim hover**
- The pusher design was built in CAD for the first time, section by section: body and tank, wing and control surfaces, tail and nozzles, rotor pods, legs, nose and wiring harness.
- The aircraft hovered in the simulator on jet vectoring alone, passed all its step tests, and survived losing a servo power rail.
- Hook: "First CAD build of the whole aircraft, and first simulated hover on jet vectoring, on the same day."

**12 Nov: concepts A and B**
- Several layouts were explored: concept A (centre load), an angular variant, a pusher variant, and concept B, the best of a 10-concept search.
- Hidden nozzles, primary structure sizing (spars, frames, hardpoints), and a lobed exhaust mixer were worked through.
- Hook: "Ten concepts in, one design out. Here's how we're narrowing down the X140."

**10 to 11 Nov: the shape of the aircraft**
- A blended wing body with twin jets, nose fuel, battery pods and folding rotors took shape in our in-house design tool.
- Independent two-axis nozzle vectoring, jet intakes, folding blades, splayed landing legs and wing sections were all added and iterated live in the tool.
- Tractor and pusher variants were both kept and compared.
- Hook: "Day one of the X140 design: a blended wing body, two jets, and rotors that fold away for cruise."

**9 Nov: kickoff**
- The X140 project started on our existing aircraft design platform, carrying over the tools, the bench-test data and the lessons from our earlier aircraft.

---

## Hooks used
(The bot or the user adds hooks here once posted, so they aren't repeated.)
