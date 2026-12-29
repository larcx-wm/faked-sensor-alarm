# Faked sensor alarm

**Starter, written 28 December 2026. The test is not designed yet and nothing has been run.**

## The idea
Use a world model's own forecast to spot faked sensor input, tampering or a hijacked machine.

## Has anyone done it?
Nearly. The method exists only in research (one November 2026 paper does nearly exactly this in simulation), while robot security vendors such as VicOne sell run-time monitoring that includes sensor and perception signals; I found no company using a world model's forecast to catch a faked camera feed.

## What is still missing
A low false-alarm version shown on a physical robot, one that survives an attacker who fakes the feed smoothly over time (the plain JEPA surprise score catches only 42 to 59 percent of such clips), and any buyer asking for it. Four further searches for a product or company and one for papers found no commercial camera-replay or frozen-feed detector for robots or drones, and no real incident surfaced. Not rechecked: the Elsight, AWARE and DETOX entries. Defence suppliers remain thinly covered, and VicOne's detection method is not public.

## The simplest thing people would do instead
Compare against an independent signal the attacker does not control: motor and force readings, a second camera, cellular position against GPS, plus signed camera feeds.

## How it could be tested
Small simulated test on the MacBook. This is a first guess.

## The test
Not designed yet. It needs the question, what gets compared, pass marks, and what would prove it wrong.

## Changes after this was written
None yet. Log each one with the time and the reason.
