# Status

## Now
Goal: Vibe passes NVIDIA SkillEvaluator's safety and quality check.
Steps:
- [x] The startup commands are in the form NVIDIA can approve (version 5.0.1)
- [x] The owner's approval of the startup commands is recorded (`.skillevaluator/hook-waivers.yaml`, until 2028-01-01); NVIDIA's check passes
- [ ] Version 5.0.1 is measured with and without Vibe (`python3 evals/run.py`, about $12; the owner said yes, started 2027-01-01)
Next: read the measurement; if it passes, commit and push the result to this branch. Until then one of Vibe's own tests fails on purpose and blocks release.
Waiting on owner: nothing
