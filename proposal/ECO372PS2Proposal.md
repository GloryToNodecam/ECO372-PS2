# ECO372H5F — Problem Set 2 — Proposal

**Due Week 8 (Tuesday, November 3). Submit to the TA. It must be approved before you proceed.**
One short paragraph per field — this is a gate, not an essay. If you cannot fill in the identifying
assumption, the project is not ready yet; come to office hours.

---

**Name / student number:**
William Mitchell 1007837236
**Question.**
The policy question, in one or two sentences. What is the treatment? What is the outcome?
Did the replacement of traffic cameras with other traffic calming measures in November 2025 actually reduce collision rates?

**Data.**
Source, unit of observation, and coverage (which units, which years). Is it already accessible, or do
you have a script that downloads it?

The data for this project comes from the City of Toronto Open Data Portal, and is comprised of two datasets: Traffic Cameras, and Traffic Collisions.

Traffic Collisions is an incident level record of every reported traffic collision within the Toronto municipal boundary dating back as far as January 2014. It contains the time of the crash in UNIX, as well as what neighborhood it occurred in.

Traffic Cameras is a dataset containing the location of every traffic camera in Toronto.

The data is pulled down from the Toronto Open Data Portal using the CKAN API.

**Design.**
DiD / RD / IV / fixed effects / other. What is the source of identifying variation — the policy change,
the cutoff, the instrument, the within-unit variation?

I will use a DiD design. The source of identifying variation will be any potential change in the difference between the treatment and control groups before and after the policy change.
**Identifying assumption (one sentence).**
What has to be true about the world for your estimate to be causal?

The trend of collision rates in areas with cameras and areas without cameras need to parallel.
**Biggest threat, and how you will check it.**
The single most likely reason your identifying assumption fails here — and the check you will actually
run to probe it (a pre-trends/event-study plot, a placebo, a density test at the cutoff, a first-stage F).

The parallel trends assumption fails, or there is some other unaccounted for difference between the two groups beyond the treatment.
I will check parallel trends by using a Wasserstein distance check, and I will also run the DiD with a fake treatment date as a second robustness check.
---
*Reminder: controlling for observables is not a design. If you propose a selection-on-observables strategy,
you must argue convincingly why conditioning closes the backdoor here, and confront what stays unobserved.*
