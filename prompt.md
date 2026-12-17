# Goal 

Let's create a file for describing the AC conversion from 110V to 220V 
for the Seagram boat. This file should be under @docs/ 

Let's have the following structure

## Shore connection

The US setup had 2 30A Marinco shore plugs. The re-wiring will now use 2 16A 
220V Marinco plug. I have already done one of the 2 plugs. 

## Breaker panel LEDs

On the AC side there are multiple LED to indicate whether a branch is energized. 
Those LEDs unfortunately had a resistance in series which was dimension for 110
and not 220. When plugged into 220 the resistance overheated and smoked. 

The fix is to use Blue Sea Systems 220V LED. Those are purchased but still need
to be installed

## Plugs

see section 'previous research' 


## Breakers (overcurrent and current leakage)

see section 'previous research'

# Previous Research

```

Wall Plugs

• Current Setup (110V US-Wired Boat):
	• The boat uses rectangular US electrical boxes fitted with standard 125V Leviton outlets wired in parallel, including a GFCI receptacle with Test/Reset buttons.
	• When wired to the GFCI's LOAD terminals, downstream outlets share its ground-fault protection; when wired in true parallel via the LINE terminals, they operate independently.
• Why It Does Not Work on 220V–230V:
	• Standard Leviton GFCI outlets are strictly rated for 125V—neither Leviton nor other US manufacturers make a 220V–240V wall-mounted GFCI receptacle.
	• Feeding European 230V shore power into a 125V GFCI immediately burns out its internal sensing electronics, triggering its safety lockout so the Test and Reset buttons become completely dead and will not latch.
	• Additionally, keeping vertical-blade 125V outlets on a 230V circuit risks someone plugging in a 110V-only appliance and causing a fire or equipment failure.
• Solutions (Keeping the Existing US Wall Box):
	• Option 1 — Drop-In US 250V Non-GFCI Receptacles: Replace the dead GFCI and its parallel outlet with 250V-rated Leviton Decora receptacles (NEMA 6-15R such as Leviton 16662-W or NEMA 6-20R such as Leviton 5842-W). They fit the existing rectangular US box and faceplate directly, use horizontal blade slots to prevent 110V plugs from fitting, and rely on a 30mA breaker at the panel for ground-fault protection.
	• Option 2 — Convert the US Box to a Standard French 2P+T Outlet (Legrand Arteor): Keep the US wall box and use Legrand's US-box modular system:
		• Support Frame: Legrand Arteor 576040 (fits 83.5 mm US screw spacing).
		• 230V Socket Module: Legrand Arteor 2P+T 16A 572021.
		• Cover Plate: Legrand Arteor 2-module US/Italian plate 575230.

Breakers: Overcurrent and Leakage

• Current US Approach Implemented on the Boat:
	• The boat has a US-style main AC panel with double-pole main breakers (typically rated for 30A at 120V), single-pole branch breakers, a reverse polarity indicator light (wired between Neutral and Ground), and a galvanic isolator at the shore-power inlet.
	• Ground-fault protection was previously handled at the individual 120V GFCI wall outlets rather than at the shore-power inlet.
• Why It Does Not Work in Europe (230V Shore Power, No Transformer):
	• No Outlet-Level GFCI on 230V: European 230V systems require 30mA residual-current protection (RCD/RCBO) at the breaker/panel level rather than inside wall outlets.
	• Reversed Polarity Risk: European marina pedestals and adapters frequently reverse Live and Neutral. Because single-pole US branch breakers only cut one wire and only sense overloads on one pole, reversed polarity can leave Neutral energized at 230V without overcurrent protection unless true 2-pole protection is placed upstream.
	• Neutral-Ground Separation & Panel Checks: With no isolation transformer, Neutral and Ground must not be bonded onboard (otherwise a 30mA breaker will trip immediately), and the Neutrals for Shore 1 and Shore 2 must stay completely separate. Also, 120V reverse-polarity indicator bulbs can burn out or trip the 30mA breaker if polarity reverses at 230V.
	• 3-Meter Inlet Rule & Amperage: Both ISO 13297 and ABYC E-11 require 30mA leakage protection within 3 meters (10 ft) of the shore-power inlet, and your two 16A inlets require 16A overcurrent protection (rather than 30A).
• Solutions for Compliance & Your Final Choice:
	• Dual ABYC E-11 (UL 489) + ISO 13297 DIN-Rail Option: Pair a true 2-pole UL 489 + IEC 60947-2 DIN-rail breaker (such as ABB SU202M-C16 or Schneider Multi9 C60BP 15A) with a separate 2P 30mA Type A RCD (such as ABB F202 A-25/0.03 or Schneider Acti9 iID A9R21225) for each inlet inside a 12-module IP65 box.
	• Single-Unit True 2P IEC 61009-1 Option: Use compact 2-module true 2P 16A 30mA Type A RCBOs (such as ABB DS202C M C16 A30 or Hager ADA516D) inside a 6- or 8-module IP65 enclosure.
	• Your Final Choice (SVB Marine Siemens 5SV1 Setup): Install the SVB Marine IP65 Waterproof Shore-Power Box (Art. 52910) right next to the shore-power inlets and galvanic isolator, expanded to protect both 16A lines:
		• Pre-installed unit: 1× Siemens 5SV1 16A 30mA RCBO inside the 15 × 10 × 10 cm IP65 box (bi-directional 1/2L and 2/1L terminals, 1 module / 18 mm wide, switches both L and N simultaneously).
		• Added components for Line 2: 1× matching slim Siemens 5SV1316-6KK16 (16A, 30mA, Type A, 1 module wide) RCBO, 2× IP68 cable glands (PG16/M20) for the second inlet/outlet cables, and 2.5 mm² insulated wire ferrules (embouts de câblage, per Page 3 of the Siemens manual and marine standards) torqued to 1.2–2.0 Nm, keeping the earth wires connected through the galvanic isolator outside the breakers.
```


# Contribution guideline

- create a dedicated branch in git to perform the task
- once the task initial implementation is complete, push to origin and create a
  pull request
- keep lines under 80 characters
- update the README.md file concisely after completing the task to help a
  coding agent understand what has been done and build on top.
- include this modified @prompt.md file into the commit/pull request (in other
  do not do git restore).
