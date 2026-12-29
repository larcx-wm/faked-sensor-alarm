# What was found: Faked sensor alarm

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 2 out of 5. **Has anyone done it?** Nearly.

## Signs anyone wants it
Weak. Robot security vendors market the risk, and Recorded Future's 2026 report on hacking robots (https://assets.recordedfuture.com/Executive-Insights/eir-2026-0505.pdf, text searched, not read in full) covers real weaknesses in Unitree robots, but those are about remote access and leaked data, not faked camera feeds. One search for real 2026 incidents with a spoofed robot camera feed found none.

## Who might pay
Possibly makers and operators of drones, security robots and defence vehicles, or a robot security vendor such as VicOne adding it as a feature. No named buyer asking for it was found.

## What the second check changed
The status holds, with three corrections. (1) The first answer left out a weakness of its main paper: with the detection method switched on, 6 of 30 clean runs also raised the alarm, so about one in five normal runs is a false alarm. The authors list this as a limitation, and physical robot tests are still future work. The 29 of 30 detections and the 1.23 second delay are correct. (2) VicOne's Rthena product page does open, at a different address from the one that returned a 404. It says an agent on the robot watches 'Sensors & perception' signals, detects anomalous signals, and names manipulated sensor data and adversarial visual cues as threats. It gives no detection method and mentions no world model, but it is closer than the first answer thought. (3) Simpler checks are older than suggested: a 2017 paper detected sensor and actuator attacks on a small real robot using ordinary motion physics, with average error rates below 1 percent and delays within 0.40 seconds. One point in favour: VicOne says the EU Machinery Regulation, which applies from 20 January 2027, requires safety-relevant data to be protected against intentional corruption. That is a general security push which existing vendors already sell into, so promise stays at 2 and does not rise.

## Closest matches
- [VicOne Rthena product page](https://vicone.com/products/rthena) (company, near): Sells software that runs on deployed robots and in the cloud, watches behaviour, commands, sensor and perception signals, flags anomalies and applies pre-approved responses; it does not say how a faked camera feed would be caught.
- [Exploiting Physical Dynamics to Detect Actuator and Sensor Attacks in Mobile Robots (RIDS)](https://arxiv.org/abs/1708.01834) (paper, near): Uses a plain model of how a small wheeled robot moves to detect sensor and actuator attacks, reporting average error rates below 1 percent over 20 experiments.
- [ViSTR-GP](https://arxiv.org/abs/2509.10948) (paper, near): On a real robot test bed, checks the robot's reported joint readings against an independent overhead camera to catch replayed data; it protects joint readings, not the camera itself.
- [Attack detection and countermeasures for autonomous navigation (US patent 12438890, Morgan State University)](https://patents.google.com/patent/US12438890B2/en) (other, near): Granted patent on detecting attacks on autonomous navigation; the search summary says it catches camera replay by comparing camera-based position with motion-sensor position, but I read only the front page of the patent.
- [Security of World-Model-Based Embodied AI (survey)](https://arxiv.org/abs/2607.28226) (paper, near): Surveys attacks on robots that use world models, including sensor spoofing, and warns that a world model used as a safety check can be fooled by the same false input.
- [Foundational World Models Accurately Detect Bimanual Manipulator Failures](https://arxiv.org/abs/2603.06987) (paper, near): Uses a world model's uncertainty as a run-time alarm for robot arm failures; it targets faults, not attackers.
- [Dynamic Watermarking and Action-Conditioned Latent Dynamics for Secure Vision-Based Controllers](https://arxiv.org/abs/2611.07403) (paper, same): Adds a small secret wobble to a robot arm's commands, predicts in a learned internal space what the camera should then show, and raises an alarm when the feed does not match; in simulation it caught 29 of 30 replayed-camera attacks with a median delay of 1.23 seconds.
- [VicOne (Rthena)](https://vicone.com/solutions/physical-ai-cybersecurity-solutions/) (company, near): Sells run-time monitoring for deployed robots that links security events to changes in robot behaviour and applies approved responses; it lists spoofed sensor data as an attack path but does not mention a world model or say how a faked camera feed is caught.
- [Elsight](https://dronedj.com/2026/10/12/drone-gps-fail-solution-elsight/) (company, near): Sells a positioning feature for drones and other uncrewed vehicles that compares GPS with a position worked out from cellular signals and raises an alert when they disagree (read in a news article, not on Elsight's own page).
- [Spoofing the Latent State (attack on LeWorldModel)](https://arxiv.org/abs/2611.00427) (paper, near): Attacks a JEPA planner and tests its own prediction-surprise score as the alarm: it flags a single faked frame every time, catches only 42 to 59 percent of clips when the faking is consistent over time, and never sees a tampered goal image.
- [AWARE](https://arxiv.org/abs/2610.32742) (paper, near): Uses a world model watching through an outside camera to spot faults such as collisions and worn motors on a real robotic crane over 240 runs; it targets faults, not attackers.
- [DETOX](https://arxiv.org/abs/2612.08621) (paper, near): Stops an attacked robot by reading only the robot's own motion and force readings, with no world model; in simulation it alarmed before 99 percent of harmful events under two attack types, though it also alarmed in 19.8 percent of all clean runs.

## Turned out not to match
- No listed item turned out to be false. The 'Dynamic Watermarking' paper is a fair 'same' match, but the first answer left out its 6 in 30 false alarms on clean runs.
- The first answer's note that Rthena's product page was unavailable is out of date: https://vicone.com/products/rthena opens.

## LLM companies it came from
AIR, Straiker, Oligo Security, BlueFlag Security, Backgrounder, Humanix, TigerByte Cyber, Reken
