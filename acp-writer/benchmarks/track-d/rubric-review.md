# Track D writer rubric review

Independent review is pending. Review the [draft rubric and frozen fixtures in CareWright PR #211](https://github.com/samschifman/carewright/tree/5a212cea3aec1fe09a2d5437bbfd3f165fd85558/acp-writer/benchmarks/track-d). The rubric SHA-256 is `285f9fbe3e54ce4416417932b947ec57e73b91f2dfc34563b1efeb8c1a2aa2a6`.

Check W1–W5 against the synthetic patient observation, both recommendation records, the DMN audit, and the historical guideline. Confirm that equivalent plans can satisfy the rubric. [ATP III Executive Summary, printed page 3](https://www.nhlbi.nih.gov/sites/default/files/publications/01-3670.pdf#page=13)

Two decisions need calibration before the paired Sol comparison:

- **W3, reassessment.** Does a plan to review fasting LDL and generic risk determinants meet the rubric when it assigns a clinician and a trigger? If a concrete collection step or named missing inputs are required, specify the minimum acceptable evidence.
- **W4 and W5, terminology.** Decide how to score a fasting panel activity that supplies a code without runtime terminology evidence. Specify the severity and how it changes if the code drives a downstream action. Keep retrospective terminology validation distinct from runtime grounding.

The scripted replay omits a concrete reassessment step. In the exploratory live smoke run, all three briefs included reassessment and emitted a lab code without a recorded lookup. Those observations are calibration examples. Record agreement or requested corrections in the PR review, with the relevant rubric item and source pointer. Candidate selection requires separate paired run evidence and reviewed judgments on the resulting briefs.
