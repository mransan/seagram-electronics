# Goal 

Let's now add an execution tracker (and folder if you think it's necessary) for 
the concrete task to be done to upgrade Seagram electronics. 

The first 2 tasks currently ongoing are:

## Re-wire N2K backbone

Seagram currently has a tiny N2K backbone which consists in the parts/E22158.md
which currently seats behind the eS97 chartplotter as a last mile conversion
 of Seatalk1 to SeatalkNG since the es97 display can only read SeatalkNG 
 data. Furthermore the current wiring does not protect against ground loop. 

 The re-wiring project/task will consist in:
- move the parts/E22158.md device at the center of the boat at the nav station
  as this is where we can mount more electronics in the future, much more space
  and better protection than the navpod box where it currently is. 
- Replace the SeaTalk1 cable which currently goes from the navstation to the 
  es97 navpod by a 9m SeatalkNG backbone. 
-  Add a T-connector in the navpod to attach the spur cable of the es97 and
   move the SeatalkNG termination plug to that connector. 
- Move the SeatalkNG power spur cable to from the NapPod to the nav station. 
  This will be the single source of power for the combined SeatalkNG and 
  SeaTalk1 network connected to the @parts/E22158.md 
- Move the SeaTalk1 spur cable to connect to a SeaTalk1 distribution block
  currently seating at the nav station. This block currently receive SeaTalk1
  from: 
  - ST60 Instrument displays which are daisy chain and thus only one SeaTalk1 
    cable is outputted for the 3 displays (depth, wind, speed)
  - Raymarine GPS (original to the boat aka 2006)
  - S2G autopilot SeaTalk1 2nd output. This is where the power cable will be
    disconnected. 

For completeness the S2G autopilot SeaTalk1 1st output is currently used to
connect to the ST6001+ controller and this one will keep the power cable 
connected.

## Wire Tank Sensors 

The goal is install and wire the 2 tank sensors I purchased (https://fr.aliexpress.com/item/1005012387264252.html?spm=a2g0o.order_list.order_list_main.5.211b5e5bHQKjHb&gatewayAdapt=glo2fra) 

The wiring will consist in:
- port tank sensor will be connect to its "WAGO hub" consisting of 2 221-412
mounted on 2 221-502. This will allow extending the short cable pair from the
sensor to a longer cable. This longer cable will run to starboard WAGO hub
- starboard tank sensor will be connected to its "WAGO hub" consisting of 4 221-412
mounted on 4 221-502. Those 4 wago will connect the 2 pairs of wire (one short
pair from the starboard sensor and one pair from the extension cable of the 
port tank sensor). The output will be a 4 cable wire which will run from the 
hub to the navstation where it will eventually be connected to the  
parts/HALMET.md device via the integration described in /Users/maximeransan/Documents/dev/seagram-electronics/docs/HALMET-integration/resistive-tank-level-sensors.md 


For each task:
- describe them
- status
- wiring schema with suggested naming convention for the parts and cable
which I can use to label and document everything. 

Identify the best way to implement the tracker and document the evolution of 
the seagram electronics. 

# Contribution guideline

- create a dedicated branch in git to perform the task
- once the task initial implementation is complete, push to origin and create a
  pull request
- keep lines under 80 characters
- update the README.md file concisely after completing the task to help a
  coding agent understand what has been done and build on top.
- include this modified @prompt.md file into the commit/pull request (in other
  do not do git restore).
