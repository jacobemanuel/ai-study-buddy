# AI Study Buddy

I built the platform for a study at TUM comparing a text tutor with a speaking avatar. As technical and product lead in a team of five, I took it from the first consent screen to the dashboard we used to review sessions and export the results.

[See this project on majewski.studio](https://majewski.studio/#p7)

[![platform tests](https://github.com/jacobemanuel/ai-study-buddy/actions/workflows/platform-tests.yml/badge.svg)](https://github.com/jacobemanuel/ai-study-buddy/actions/workflows/platform-tests.yml)

`Human-AI interaction` · `Experimental software` · `TypeScript` · `React` · `Supabase` · `Embodied AI`

| Context | My role | Study design | Public scope |
|---|---|---|---|
| Course project for Human-AI Interaction at the Technical University of Munich | Technical and product lead | 30-participant comparison of two AI-tutor conditions | Platform code with tests in CI, methodology and de-identified interface views |

![Participant entry to the AI Study Buddy experiment](media/participant-entry.png)

## Research question

Would people trust an AI tutor more, stay more engaged or learn more if they could see and hear it?

We taught the same material in both groups. My platform linked each conversation to the participant’s answers before and after the lesson, so the team could follow an individual session from start to finish.

**[Explore the platform](platform/) · [See the study flow](#study-flow) · [How we reviewed sessions](#keeping-the-study-measurable)**

**What we found.** In our 30-participant study, the text group went from 76% to 93% on the knowledge test and the avatar group from 72% to 97%. These are the rounded group means from Figure 2 of our course report. The difference in learning gains between tutors was statistically inconclusive.

## Two tutor experiences, one learning task

Both conditions used the same learning material and the same overall study sequence. The interfaces differed in interaction modality, provider behavior and presentation.

| Text tutor | Embodied-avatar tutor |
|---|---|
| Written chat with a streaming AI tutor next to the learning material | Spoken conversation with a real-time video avatar, plus a transcript and a participant-controlled microphone |

![Condition selection implemented in the study platform](media/study-conditions.png)

### Text tutor

![Text-based tutor condition](media/text-tutor-condition.png)

### Embodied-avatar tutor

![Embodied-avatar tutor condition](media/avatar-tutor-condition.png)

I call this **text tutor versus embodied-avatar tutor** because it isn't an isolated test of embodiment. Voice, provider behavior and parts of the interface changed too.

## Study flow

The platform runs the whole study:

1. Show study information, informed consent and age eligibility.
2. Record demographics and a pre-test baseline.
3. Route participants into a text or avatar condition.
4. Keep the tutor in sync with the active learning slide.
5. Capture dialogue, answers and time-on-task without storing raw audio or camera video in the study database.
6. Run a structured post-test covering experience, knowledge and open feedback.
7. Detect incomplete or suspicious sessions and require a researcher to validate them.
8. Export filtered CSV, JSON and PDF artifacts for independent analysis.

Every step can be traced from the participant's screen to the final dataset. Critical study writes go through explicit server operations with a bounded retry path and diagnostic metadata, so moving on to the next screen never counts as proof that the data was saved.

| Consent | Baseline | Experience assessment | Knowledge check |
|---|---|---|---|
| ![Informed-consent step](media/protocol-consent.png) | ![Pre-test baseline](media/protocol-pretest.png) | ![Post-intervention experience assessment](media/protocol-experience.png) | ![Post-test knowledge check](media/protocol-knowledge.png) |

*One continuous study flow: informed consent, baseline measurement, the assigned learning condition, experience ratings and a post-test knowledge check.*

## Stack

- **React, TypeScript and Vite** for the participant flow and the researcher dashboard.
- **Supabase Postgres** stores study sessions, answers, timing records, dialogue turns and validation state.
- **Supabase Auth and role checks** keep participant, researcher, mentor and owner workflows apart.
- **Deno Edge Functions** handle participant-data writes and calls to external AI services.
- **An OpenAI-compatible streaming endpoint** powers the text tutor.
- **Anam AI** provides the real-time embodied avatar, the speech pipeline and the transcript events.
- **A separate image-generation service** is behind an optional prompt playground in both learning conditions.

The architecture keeps study state separate from service state. If an external tutor or avatar session fails, the experimental record still has an explicit status. So the researcher can tell a technical interruption from a completed response.

## Keeping the study measurable

Each session gets a random ID. The platform records answers, timestamps, tutor dialogue and how long people spend on each page and slide. It also logs completion state and validation decisions. Participant names and email addresses aren't part of the study flow.

The researcher dashboard supports:

- completeness checks across demographics, pre-test, learning and post-test
- timing-based flags for sessions that progress implausibly fast
- reading through text and avatar transcripts
- explicit accept or reject decisions before a session goes into analysis
- condition-level pre/post summaries
- question-level performance, timing and exploratory correlations
- filtered exports for independent analysis

![Research dashboard with aggregate study and data-quality views](media/research-dashboard.png)

*The snapshot uses the "Completed Only" filter and shows 15 completed sessions, 7 with the text tutor and 8 with the avatar. Flagged sessions are in it only after a researcher has accepted them. Eight were excluded after review and three were still waiting for it. The validated sample can differ from statistic to statistic after completion checks, exclusions and missing-data rules.*

The dashboard shows one point in the review process. The results above come from the course report.

## Limitations

The apparatus supports condition-specific entry links. There's also a manual condition-selection route. A rigorous deployment has to document which route was used and how assignment was controlled.

Time correlations in a small validated subset are exploratory. They can generate hypotheses. They don't show that session duration or avatar exposure caused a learning outcome. The same applies to the reported pre/post knowledge gains: they describe improvement across the learning experience, but do not establish which interface component caused it or demonstrate equivalence between the two conditions.

The final review step lets researchers inspect a flagged session before deciding whether to include it.

## Privacy

- no participant names or email addresses are required
- raw microphone audio and camera video are streamed and the study database doesn't store them
- dialogue transcripts and free-text answers are stored for research review
- participants are told not to enter personal information in free text
- sessions can be withdrawn and excluded from analysis
- public portfolio media contains no participant records

## My contribution

I designed the system and implemented the study flow, tutor integrations, database, server functions, session checks, researcher dashboard and exports. I also deployed the platform and debugged it during the study.

My teammates worked on the research questions, study materials, analysis, report and media.

## A design choice I would reuse

I kept the lesson separate from the tutor interface. That let us reuse the same material, timing checks and test questions when we switched from written chat to a speaking avatar.

## Public scope

The platform's code is in [`platform/`](platform/), with 54 tests that run in CI. Participant data, the study's backend project and all service credentials are left out on purpose. The code is a clean snapshot and doesn't mirror the private development history.
