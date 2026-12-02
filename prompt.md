# Goal 

Let's make a project refactor to better organize the information:
- Let's move the 'integration with resistive tank sensor' section from the 
  @parts/HALMET.md part file to a standalone file similar to 
  @docs/1-wire-engine-temperature-probes.md. This way we cleanly separate
  the HALMET part description from the its various integrations with sensor
- Let's create a subfolder in @docs/HALMET-integration/ where the 1-wire, 
  autopilot, bilge pump, i2c-barometric, i2c-imu-heading, racor, and the file
  created in the previous point.  

# Contribution guideline

- create a dedicated branch in git to perform the task
- once the task initial implementation is complete, push to origin and create a
  pull request
- keep lines under 80 characters
- update the README.md file concisely after completing the task to help a
  coding agent understand what has been done and build on top.
- include this modified @prompt.md file into the commit/pull request (in other
  do not do git restore).
