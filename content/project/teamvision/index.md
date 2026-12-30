---
title: "TeamVision: AI-powered analytics to support healthcare simulation debriefing"
layout: research
homepage_title: "TeamVision: AI-powered analytics for healthcare simulation"
summary: "After a simulated emergency, how can a team tell whether a call for help was heard? TeamVision turns speech and movement into visual summaries that students and educators can explore together during a debrief."
weight: 10
show_on_homepage: true
website: https://teamworkanalytics.net/
logo: logo.png
# Use the DOI in each publication’s index.md.
papers:
- 10.1016/j.ijaied.2026.100011
- 10.1145/3706598.3713395
- 10.22318/cscl2025.323151
- 10.1111/bjet.13476
- 10.1016/j.ecns.2026.102044
images:
- src: debrief.png
  alt: An educator pointing to a communication network on a projected dashboard
  caption: During a debrief, an educator can ask the team to explain a pattern in the data.
- src: tablet.png
  alt: TeamVision tablet dashboard with a timeline, communication network, communication behaviours and ward map.
  caption: On the tablet, an educator can select a moment on the timeline and choose which views to share with the team.
funding: TeamVision is funded by the Australian Research Council through the Discovery Project *Human-centred Teamwork Analytics* (DP210100060).
panorama:
  src: ward.webp
  alt: Two groups in a simulated ward. One assigns and accepts a task while the other discusses a patient’s oxygen level.
  caption: Two conversations unfold at once. How does information travel between beds?
---
## Who heard the change in the patient’s condition?

At one bedside, a student asks a teammate to give an injection. Across the ward, another student reports a patient’s oxygen level. Both conversations matter. During the debrief, how can the team piece together what each person knew and when?

We developed **TeamVision** to help students and educators revisit moments like these immediately after a healthcare simulation. The system combines speech detection and automated transcription with sensor data about where team members stood and which way they faced.

## From a moment on the timeline to a conversation

An educator can select the moment a second nurse entered the ward, then show the team a map of their positions alongside a diagram of who spoke with whom. That opens up a question for the arriving nurse. *What did you know about the patient when you stepped in, and how did you find out?*

The diagram alone cannot tell us whether a message was understood. Comparing the visual record with what each person remembers can help the team decide how to share critical information during the next handover.

In our [CHI 2025 study](https://doi.org/10.1145/3706598.3713395), six educators used TeamVision in debriefs with 56 teams involving 221 students. We explored how educators used the dashboard to guide discussion and what students and educators found useful or challenging.
