<details open>
<summary>🗒 <b>2025-11-30</b> <b>18:00-18:10</b> </summary>
Focus: Iteration 5 Demo & Release Wrap-up

Recorder: ShuXian Chow
PM: Dongwan Ha

- **장세희**
  - ✅ **Yesterday:** Finalized alignment fixes on the voting summary screens and rehearsed the full demo script.
  - 🧵 **Today:** Lead the live Iteration 5 demo, capture video evidence, and annotate takeaways for the wiki.
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Smoke-tested the release candidate on both Pixel and Galaxy devices, updating the QA checklist.
  - 🧵 **Today:** Facilitate TA Q&A during the demo and polish the final release notes snippet.
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Ran smoke tests on team sync/resend flows and trimmed noisy instrumentation logs.
  - 🧵 **Today:** Monitor Firestore metrics during the demo and log any regressions for retro.
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Re-recorded onboarding flows and sanitized analytics events for publication.
  - 🧵 **Today:** Provide backup demo devices and ship the final startup telemetry configuration.
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Double-checked production Firebase rules and Food DB seeding scripts.
  - 🧵 **Today:** Tag the v1.5 release and keep backend dashboards ready for rapid rollback if needed.
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-11-29</b> <b>18:00-18:10</b> </summary>
Focus: Release Candidate Sign-off

Recorder: Dongwan Ha

- **장세희**
  - ✅ **Yesterday:** Validated vote and veto flows with the merged timer patch.
  - 🧵 **Today:** Merge the last UI polish PR and prep talking points for tomorrow's demo.
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Triaged TA-raised UI/UX bugs and documented decisions in the spec.
  - 🧵 **Today:** Coordinate PR approvals and ensure assets/specs are linked in the wiki.
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Verified Firestore indexes for team list and invitation search queries.
  - 🧵 **Today:** Cut the release branch and rerun the regression suite.
  - ‼️ **Blockers:** Build pipeline queue adds ~20 min delay

- **안종혁**
  - ✅ **Yesterday:** Completed the UAT changelog and attached meeting recordings.
  - 🧵 **Today:** Update wiki metrics and schedule the final dry-run with TA.
  - ‼️ **Blockers:** Waiting for the last analytics export from Mixpanel

- **쉬슈잔**
  - ✅ **Yesterday:** Validated backend log retention and trimmed noisy traces.
  - 🧵 **Today:** Tag the RC build and execute post-merge smoke tests.
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-11-28</b> <b>18:00-18:10</b> </summary>
Focus: Final UAT Polish

Recorder: Sehee Jang

- **장세희**
  - ✅ **Yesterday:** Fixed the multi-device voting animation glitch flagged in chat.
  - 🧵 **Today:** Bundle the remaining UI adjustments and verify color contrast targets.
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Refined the UAT design spec and updated the acceptance criteria board.
  - 🧵 **Today:** Align the PM deck with latest screenshots and prep the TA agenda.
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Addressed roster rename bugs and retested sync with offline devices.
  - 🧵 **Today:** Pair-test invite plus veto handoff scenarios.
  - ‼️ **Blockers:** Need QA to finish data reset before rerun (ETA tonight)

- **안종혁**
  - ✅ **Yesterday:** Cleaned onboarding copy and localized success screens.
  - 🧵 **Today:** Verify analytics events for every onboarding step.
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Added alerting rules for long-running Retrofit calls.
  - 🧵 **Today:** Run a load-test subset to ensure Food DB scaling remains stable.
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-11-27</b> <b>18:00-18:10</b> </summary>
Focus: UAT Prep for TA Feedback

Recorder: Jonghyuk Ahn

- **장세희**
  - ✅ **Yesterday:** Completed veto round log export and updated facilitator notes.
  - 🧵 **Today:** Final rehearsal for the UAT script and verify Zoom recording setup.
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Consolidated TA feedback and highlighted open UX asks.
  - 🧵 **Today:** Drive the UAT dry-run checklist and ensure participants have accounts.
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Synced team roster data with staging.
  - 🧵 **Today:** Set up sample teams for the upcoming TA session.
  - ‼️ **Blockers:** Waiting for Sehee's final candidate set to preload

- **안종혁**
  - ✅ **Yesterday:** Drafted TA-friendly onboarding instructions.
  - 🧵 **Today:** Prepare fallback accounts and review success metrics.
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Deployed a hotfix for slow vote aggregation jobs.
  - 🧵 **Today:** Monitor backend logs during the UAT prep run.
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-11-26</b> <b>18:00-18:10</b> </summary>
Focus: Retrofit Forgot-Password Hotfix

Recorder: SiOn Kang

- **장세희**
  - ✅ **Yesterday:** Ported the voting summary card to the new typography scale.
  - 🧵 **Today:** Regression test the flow once the Retrofit patch lands.
  - ‼️ **Blockers:** Waiting on the backend build to finish

- **강시온**
  - ✅ **Yesterday:** Updated UX copy for the forgot-password screen.
  - 🧵 **Today:** Validate that Kotlin/Retrofit error states match the spec.
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Reviewed integration test coverage for invites.
  - 🧵 **Today:** Pair with backend on the check-email API handshake.
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Updated onboarding docs with the password reset flow.
  - 🧵 **Today:** Add instrumentation for the new Retrofit retries.
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Fixed the Retrofit check-email API and added tests.
  - 🧵 **Today:** Deploy the patch to staging and update Postman collections.
  - ‼️ **Blockers:** Need the Firebase Functions redeploy slot at 19:30

</details>

---

<details>
<summary>🗒 <b>2025-11-25</b> <b>18:00-18:10</b> </summary>
Focus: UI/UX Advancements

Recorder: ShuXian Chow
PM: Dongwan Ha

- **장세희**
  - ✅ **Yesterday:** Added safe-area padding and haptic cues in the voting UI.
  - 🧵 **Today:** Polish the sticky header and confirm gestures behave on iPhone SE.
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Curated before/after clips for UI improvements.
  - 🧵 **Today:** Collect PM sign-off on the updated storyboard.
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Delivered the responsive grid for My Teams.
  - 🧵 **Today:** Wire up shimmer skeletons and test accessibility labels.
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Tweaked typography in the onboarding slider.
  - 🧵 **Today:** Sync with Sehee on the final accent colors to keep branding consistent.
  - ‼️ **Blockers:** Waiting for the final Figma export from Sion

- **쉬슈잔**
  - ✅ **Yesterday:** Exposed theme flag APIs for the UI toggles.
  - 🧵 **Today:** Document the new endpoints and run contract tests.
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-11-24</b> <b>18:00-18:10</b> </summary>
Focus: Unit Testing Marathon

Recorder: Dongwan Ha

- **장세희**
  - ✅ **Yesterday:** Scoped model and ViewModel test cases for the voting session.
  - 🧵 **Today:** Implement the model + ViewModel unit tests (P63).
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Helped outline Activity-level test plans.
  - 🧵 **Today:** Pair on Activity class tests (P64) and document results.
  - ‼️ **Blockers:** Emulator farm is slow but manageable

- **하동완**
  - ✅ **Yesterday:** Built screen-level test scaffolding.
  - 🧵 **Today:** Finish Compose screen tests (P65) and push the coverage report.
  - ‡️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Wired the integration test harness skeleton.
  - 🧵 **Today:** Kick off the end-to-end suite (P66) once mocks stabilize.
  - ‼️ **Blockers:** Login stub is flaky; issue filed

- **쉬슈잔**
  - ✅ **Yesterday:** Provided backend fakes for testing.
  - 🧵 **Today:** Seed deterministic data and fix failing mocks.
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-11-23</b> <b>18:00-18:10</b> </summary>
Focus: Test Data Setup

Recorder: Sehee Jang

- **장세희**
  - ✅ **Yesterday:** Documented vote result scenarios needed for unit tests.
  - 🧵 **Today:** Generate JSON fixtures for success and failure paths.
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Gathered UX acceptance criteria for the scenarios.
  - 🧵 **Today:** Update Confluence with the mapping between scenarios and screens.
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Cleaned Firestore emulator data.
  - 🧵 **Today:** Seed reusable team/member fixtures.
  - ‼️ **Blockers:** Waiting on the final candidate list from Food DB tonight

- **안종혁**
  - ✅ **Yesterday:** Set up Detox-style onboarding scripts.
  - 🧵 **Today:** Convert the script into an instrumentation step for CI.
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Added CLI toggles for backend seeds.
  - 🧵 **Today:** Provide stubbed responses through the Cloud Functions emulator.
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-11-22</b> <b>18:00-18:10</b> </summary>
Focus: Design Pattern Planning

Recorder: SiOn Kang

- **장세희**
  - ✅ **Yesterday:** Reviewed open PRs for the voting logic refactor.
  - 🧵 **Today:** Draft the new design-pattern plan for the voting module while holding implementation until coding stabilizes.
  - ‼️ **Blockers:** Waiting for the remaining coding tasks to finalize before applying the patterns

- **강시온**
  - ✅ **Yesterday:** Updated the spec doc with placeholders for the upcoming refactor.
  - 🧵 **Today:** Sync with Sehee on diagrams and share the timeline with TA.
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Cleaned the team module to prepare for pattern injections.
  - 🧵 **Today:** Identify code paths impacted by the future refactor.
  - ‼️ **Blockers:** Need Sehee's finalized diagram for dependency mapping

- **안종혁**
  - ✅ **Yesterday:** Verified onboarding components are isolated from the refactor.
  - 🧵 **Today:** Document integration points and alert QA about regression needs.
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Reviewed backend contracts for compatibility.
  - 🧵 **Today:** Provide guidelines for API clients once the new patterns land.
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-11-21</b> <b>18:00-18:10</b> </summary>
Focus: Voting & Veto Fixes

Recorder: Jonghyuk Ahn

- **장세희**
  - ✅ **Yesterday:** Analyzed crash logs from the veto fragment.
  - 🧵 **Today:** Ship the main voting feature fix (P61) and verify scoreboard updates.
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Documented veto round flows for QA.
  - 🧵 **Today:** Pair with Sehee on UX validation for the veto fix (P62).
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Monitored Firestore latency during vote writes.
  - 🧵 **Today:** Add extra logging for the veto stage to support debugging.
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Ensured onboarding retention metrics were unaffected.
  - 🧵 **Today:** Update in-app messaging to highlight the improved voting flow.
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Added backend guard rails for duplicate votes.
  - 🧵 **Today:** Deploy the API patch and rerun contract tests.
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-11-20</b> <b>18:00-18:10</b> </summary>
Focus: Food Database Expansion

Recorder: Dongwan Ha

- **장세희**
  - ✅ **Yesterday:** Coordinated with backend on the new cuisine tags.
  - 🧵 **Today:** Update the voting module to surface the additional variants.
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Validated user stories tied to the Food DB expansion.
  - 🧵 **Today:** Update documentation and UI copy for the new options.
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Adjusted team filter logic for the larger dataset.
  - 🧵 **Today:** Ensure My Teams caching handles 300+ menu entries.
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Synced profile preferences with the new categories.
  - 🧵 **Today:** Build a migration script to add sensible defaults.
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Imported 50 new menu variants (P60).
  - 🧵 **Today:** Validate the seeding script and share the CSV snapshot.
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-11-19</b> <b>18:00-18:10</b> </summary>
Focus: Food DB QA

Recorder: ShuXian Chow

- **장세희**
  - ✅ **Yesterday:** Verified the candidate list uses the updated Food DB.
  - 🧵 **Today:** Run UI tests to ensure menu chips wrap correctly with more entries.
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Reviewed the Food DB spec updates.
  - 🧵 **Today:** Update the requirements doc to reflect the larger variant count.
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Monitored Firestore cost for the new dataset.
  - 🧵 **Today:** Optimize queries for menu search and paging.
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Extended profile preference toggles to support the new cuisines.
  - 🧵 **Today:** QA the onboarding steps with the expanded options.
  - ‼️ **Blockers:** Waiting on the latest asset icons

- **쉬슈잔**
  - ✅ **Yesterday:** Ran data validation on the Food DB import.
  - 🧵 **Today:** Provide a summary report and attach it to the wiki.
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-11-18</b> <b>18:00-18:10</b> </summary>
Focus: Spec Alignment

Recorder: SiOn Kang

- **장세희**
  - ✅ **Yesterday:** Drafted the checklist for the upcoming voting fixes.
  - 🧵 **Today:** Sync with PM on acceptance criteria for P61/P62.
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Organized the requirements board with the new due dates.
  - 🧵 **Today:** Share the updated timeline snapshot to the Discord channel.
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Reviewed the integration test plan from QA.
  - 🧵 **Today:** Outline data dependencies for the upcoming unit tests.
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Confirmed onboarding analytics requirements.
  - 🧵 **Today:** Align with backend on event naming for the next release.
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Created a checklist for Retrofit and Firestore updates.
  - 🧵 **Today:** Provide ETAs for the API surfaces needed next week.
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-11-17</b> <b>18:00-18:10</b> </summary>
Focus: Weekly Planning

Recorder: Sehee Jang
PM: Dongwan Ha

- **장세희**
  - ✅ **Yesterday:** Wrapped up the Iteration 4 retro and cleaned the backlog.
  - 🧵 **Today:** Prioritize voting fixes and Food DB work for the new sprint.
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Gathered TA comments from the weekend sync.
  - 🧵 **Today:** Update the Notion board and assign owners for new tasks.
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Documented team sync issues from support pings.
  - 🧵 **Today:** Plan instrumentation to monitor invitations this week.
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Cleaned the onboarding analytics backlog.
  - 🧵 **Today:** Prepare UAT onboarding scenario scripts.
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Reviewed server metrics after Iteration 4 release.
  - 🧵 **Today:** Schedule backend maintenance windows for the sprint.
  - ‼️ **Blockers:** None

</details>

---

<details open>
<summary>🗒 <b>2025-11-16</b> <b>18:00-18:10</b> </summary>
Focus: Final Day & Preparation

Recorder: Jonghyuk Ahn

- **장세희**
  - ✅ **Yesterday:** Final testing of voting flow end-to-end, prepare demo demo materials
  - 🧵 **Today:** Update Git Wiki
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Review and update team management documentation, prepare demo summary
  - 🧵 **Today:** Final LLM refinement for iteration 4 
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Final integration testing for team features, prepare demo materials
  - 🧵 **Today:** Final LLM refinement for iteration 4 
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Finalize demo deliverables, coordinate demo preparation, review all features for completeness
  - 🧵 **Today:** Update Git Wiki
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Final backend deployment verification, prepare API documentation updates
  - 🧵 **Today:** Small fix on Food Database (Refined meal_type)
  - ‼️ **Blockers:** None

</details>

---

<details open>
<summary>🗒 <b>2025-11-15</b> <b>18:00-18:10</b> </summary>
Focus: Final Day & Preparation

Recorder: ShuXian Chow

- **장세희**
  - ✅ **Yesterday:** Completed voting session UI refinements and tested veto round functionality
  - 🧵 **Today:** Final testing of voting flow end-to-end, prepare demo demo materials
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Fixed team invitation link generation and tested team join flow
  - 🧵 **Today:** Review and update team management documentation, prepare demo summary
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Completed team list UI updates and real-time member synchronization
  - 🧵 **Today:** Final integration testing for team features, prepare demo materials
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Completed AI recommendation API integration and tested Top-5 menu generation
  - 🧵 **Today:** Finalize demo deliverables, coordinate demo preparation, review all features for completeness
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Completed backend API endpoint testing and fixed authentication token refresh issues
  - 🧵 **Today:** Final backend deployment verification, prepare API documentation updates
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-11-14</b> <b>18:00-18:10</b> </summary>

Recorder: Dongwan Ha

- **장세희**
  - ✅ **Yesterday:** Fixed voting session UI bugs and improved user feedback messages
  - 🧵 **Today:** Complete voting session UI refinements, test veto round functionality
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Tested team invitation flow and fixed link generation issues
  - 🧵 **Today:** Fix team invitation link generation, test team join flow end-to-end
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Implemented real-time member synchronization using Firestore listeners
  - 🧵 **Today:** Complete team list UI updates, test real-time updates
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Tested AI recommendation API with various team profiles and fixed constraint filtering
  - 🧵 **Today:** Complete AI recommendation API integration, test Top-5 menu generation
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Fixed authentication token refresh issues and tested session management
  - 🧵 **Today:** Complete backend API endpoint testing, verify all endpoints work correctly
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-11-13</b> <b>18:00-18:10</b> </summary>

Recorder: SiOn Kang

- **장세희**
  - ✅ **Yesterday:** Integrated voting session with backend API and tested vote submission
  - 🧵 **Today:** Fix voting session UI bugs, improve user feedback messages
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Completed team invitation link sharing functionality
  - 🧵 **Today:** Test team invitation flow, fix any link generation issues
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Added real-time updates for team member changes using Firestore listeners
  - 🧵 **Today:** Test real-time updates, implement member synchronization
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Optimized recommendation algorithm and tested with various team profiles
  - 🧵 **Today:** Test AI recommendation API with different team profiles, fix constraint filtering
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Added session state management endpoints and tested vote aggregation logic
  - 🧵 **Today:** Fix authentication token refresh issues, test session management
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-11-12</b> <b>18:00-18:10</b> </summary>

Recorder: Sehee Jang

- **장세희**
  - ✅ **Yesterday:** Completed veto round UI implementation and vote aggregation logic
  - 🧵 **Today:** Integrate voting session with backend API, test full voting flow
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Completed team detail page with member list and session history
  - 🧵 **Today:** Implement team invitation link sharing functionality
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Fixed team list sorting by recent activity and implemented team leave functionality
  - 🧵 **Today:** Add real-time updates for team member changes using Firestore listeners
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Integrated OpenAI API for menu recommendations and tested constraint filtering
  - 🧵 **Today:** Optimize recommendation algorithm, test with various team profiles
  - ‼️ **Blockers:** API rate limiting needs monitoring

- **쉬슈잔**
  - ✅ **Yesterday:** Implemented vote submission endpoints and result calculation API
  - 🧵 **Today:** Add session state management endpoints, test vote aggregation logic
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-11-11</b> <b>18:00-18:10</b> </summary>

Recorder: ShuXian Chow

- **장세희**
  - ✅ **Yesterday:** Implemented Top-2 selection functionality and started veto round UI
  - 🧵 **Today:** Complete veto round UI implementation, implement vote aggregation logic
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Started team detail page implementation with member list
  - 🧵 **Today:** Complete team detail page with member list and session history
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Implemented team join functionality and tested Firestore queries
  - 🧵 **Today:** Fix team list sorting by recent activity, implement team leave functionality
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Implemented constraint filtering logic and tested recommendation generation
  - 🧵 **Today:** Integrate OpenAI API for menu recommendations, test constraint filtering
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Created voting session API endpoints and candidate generation endpoint
  - 🧵 **Today:** Implement vote submission endpoints, create result calculation API
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-11-10</b> <b>18:00-18:10</b> </summary>

Recorder: ShuXian Chow
PM: Jonghyuk Ahn

- **장세희**
  - ✅ **Yesterday:** Completed candidate display UI and voting interface components
  - 🧵 **Today:** Implement Top-2 selection functionality, start veto round UI
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Completed team creation flow and basic team list display
  - 🧵 **Today:** Start team detail page implementation with member list
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Fixed Firestore queries for team data retrieval
  - 🧵 **Today:** Implement team join functionality, test Firestore queries
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Set up OpenAI API integration and implemented basic prompt structure
  - 🧵 **Today:** Implement constraint filtering logic, test recommendation generation with sample data
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Implemented team creation and join API endpoints with Firestore integration
  - 🧵 **Today:** Create voting session API endpoints, implement candidate generation endpoint
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-11-09</b> <b>18:00-18:10</b> </summary>

Recorder: Dongwan Ha

- **장세희**
  - ✅ **Yesterday:** Implemented candidate list UI and voting interaction components
  - 🧵 **Today:** Complete candidate display UI, implement voting interface components
  - ‼️ **Blockers:** Waiting for backend recommendation API

- **강시온**
  - ✅ **Yesterday:** Started implementing team creation UI and team list screen
  - 🧵 **Today:** Complete team creation flow, implement basic team list display
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Implemented team join functionality and Firestore team queries
  - 🧵 **Today:** Fix Firestore queries for team data retrieval, test team operations
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Researched OpenAI API integration and designed prompt structure
  - 🧵 **Today:** Set up OpenAI API integration, implement basic prompt structure for menu recommendations
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Designed team management API structure and implemented team creation endpoint
  - 🧵 **Today:** Implement team creation and join API endpoints with Firestore integration
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-11-08</b> <b>18:00-18:10</b> </summary>

Recorder: SiOn Kang

- **장세희**
  - ✅ **Yesterday:** Completed voting session activity layout and started candidate display
  - 🧵 **Today:** Implement candidate list UI, create voting interaction components
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Completed onboarding flow testing and fixed profile update issues
  - 🧵 **Today:** Start implementing team creation UI and team list screen
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Implemented team data models and repository structure
  - 🧵 **Today:** Implement team join functionality, create Firestore team queries
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Completed profile update feature and tested preference changes
  - 🧵 **Today:** Research OpenAI API integration for menu recommendations, design prompt structure
  - ‼️ **Blockers:** Need API key setup

- **쉬슈잔**
  - ✅ **Yesterday:** Completed profile update API endpoints and tested Firestore updates
  - 🧵 **Today:** Design team management API structure, implement team creation endpoint
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-11-07</b> <b>18:00-18:10</b> </summary>

Recorder: Sehee Jang

- **장세희**
  - ✅ **Yesterday:** Started implementing voting session UI components
  - 🧵 **Today:** Complete voting session activity layout, start candidate display implementation
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Tested onboarding flow end-to-end and fixed UI/UX issues
  - 🧵 **Today:** Complete onboarding flow testing, fix any remaining profile update issues
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Implemented team Firestore operations and team list queries
  - 🧵 **Today:** Complete team data models, finalize team repository structure
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Started implementing profile update feature
  - 🧵 **Today:** Complete profile update feature, test preference changes
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Implemented profile API endpoints and tested profile retrieval
  - 🧵 **Today:** Complete profile update API endpoints, test Firestore updates
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-11-06</b> <b>18:00-18:10</b> </summary>

Recorder: ShuXian Chow

- **장세희**
  - ✅ **Yesterday:** Completed voting session ViewModel and repository structure
  - 🧵 **Today:** Start implementing voting session UI components and candidate display
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Completed onboarding hard constraints and soft preferences screens
  - 🧵 **Today:** Test onboarding flow end-to-end, fix any UI/UX issues
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Completed team data models and started team repository implementation
  - 🧵 **Today:** Implement team Firestore operations and team list queries
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Completed profile display screen and started profile edit functionality
  - 🧵 **Today:** Implement profile update feature, test preference changes
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Completed profile API endpoints and tested profile retrieval
  - 🧵 **Today:** Implement profile update API endpoints, test Firestore updates
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-11-05</b> <b>18:00-18:10</b> </summary>

Recorder: ShuXian Chow

- **장세희**
  - ✅ **Yesterday:** Continued voting session ViewModel development and designed voting UI structure
  - 🧵 **Today:** Complete voting session ViewModel and repository structure
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Started implementing onboarding screens for hard constraints and soft preferences
  - 🧵 **Today:** Complete onboarding hard constraints and soft preferences screens
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Implemented team data models and started team repository development
  - 🧵 **Today:** Complete team data models, start team repository implementation
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Started implementing user profile display and edit screens
  - 🧵 **Today:** Complete profile display screen, start profile edit functionality
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Designed profile API endpoints and implemented profile retrieval functionality
  - 🧵 **Today:** Complete profile API endpoints, test profile retrieval
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-11-04</b> <b>18:00-18:10</b> </summary>

Recorder: Dongwan Ha

- **장세희**
  - ✅ **Yesterday:** Completed voting session data models and started ViewModel implementation
  - 🧵 **Today:** Continue voting session ViewModel development, design voting UI structure
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Completed user profile data models and repository interfaces
  - 🧵 **Today:** Start implementing onboarding screens for hard constraints and soft preferences
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Completed team list UI mockup and started team data model design
  - 🧵 **Today:** Implement team data models and start team repository development
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Completed app startup page and navigation setup
  - 🧵 **Today:** Start implementing user profile display and edit screens
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Completed authentication flow testing and fixed token refresh issues
  - 🧵 **Today:** Design profile API endpoints, implement profile retrieval functionality
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-11-03</b> <b>18:00-18:10</b> </summary>

Recorder: SiOn Kang

- **장세희**
  - ✅ **Yesterday:** Designed voting session architecture and started ViewModel implementation
  - 🧵 **Today:** Complete voting session data models, continue ViewModel implementation
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Started user profile feature design and data model planning
  - 🧵 **Today:** Complete user profile data models and repository interfaces
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Designed team management UI mockups and data structure
  - 🧵 **Today:** Complete team list UI mockup, start team data model design
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Reviewed profile requirements and planned profile management features
  - 🧵 **Today:** Complete app startup page, set up navigation
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Planned backend API structure for profile and team features
  - 🧵 **Today:** Complete authentication flow testing, fix token refresh issues
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-11-02</b> <b>18:00-18:10</b> </summary>
Focus: Kickoff

Recorder: ShuXian Chow
PM: Jonghyuk Ahn

- **장세희**
  - ✅ **Yesterday:** Reviewed voting session requirements and started data model design
  - 🧵 **Today:** Design voting session architecture, start ViewModel implementation
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Completed demo deliverables review
  - 🧵 **Today:** Start user profile feature design and data model planning
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Completed team feature requirements analysis
  - 🧵 **Today:** Design team management UI mockups and data structure
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Completed app startup page implementation
  - 🧵 **Today:** Review profile requirements, plan profile management features
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Completed authentication feature testing and documentation
  - 🧵 **Today:** Plan backend API structure for profile and team features
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-11-01</b> <b>18:00-18:10</b> </summary>

Recorder: ShuXian Chow

- **장세희**
  - ✅ **Yesterday:** Prepared demo planning and reviewed voting session requirements
  - 🧵 **Today:** Review voting session requirements, start data model design
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Completed project wrap-up tasks
  - 🧵 **Today:** Complete project deliverables review, prepare for demo
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Analyzed team feature requirements from user stories
  - 🧵 **Today:** Complete team feature requirements analysis
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Continued app startup page implementation
  - 🧵 **Today:** Complete app startup page implementation
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Completed authentication feature documentation
  - 🧵 **Today:** Complete authentication feature testing and documentation
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-10-31</b> <b>18:00-18:10</b> </summary>

Recorder: Sehee Jang
PM: Jonghyuk Ahn

- **장세희**
  - ✅ **Yesterday:** Completed project review and prepared for demo
  - 🧵 **Today:** Prepare demo planning, review voting session requirements
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Worked on project wrap-up tasks
  - 🧵 **Today:** Complete project wrap-up tasks
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Started analyzing team feature requirements
  - 🧵 **Today:** Analyze team feature requirements from user stories
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Started app startup page implementation
  - 🧵 **Today:** Continue app startup page implementation
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Worked on authentication feature documentation
  - 🧵 **Today:** Complete authentication feature documentation
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-10-30</b> <b>18:00-18:10</b> </summary>

Recorder: Dongwan Ha

- **장세희**
  - ✅ **Yesterday:** Reviewed project deliverables and prepared demo planning
  - 🧵 **Today:** Complete project review, prepare for demo
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Worked on project documentation
  - 🧵 **Today:** Work on project wrap-up tasks
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Reviewed team feature requirements
  - 🧵 **Today:** Start analyzing team feature requirements
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Planned app startup page features
  - 🧵 **Today:** Start app startup page implementation
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Tested authentication features
  - 🧵 **Today:** Work on authentication feature documentation
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-10-29</b> <b>18:00-18:10</b> </summary>

Recorder: SiOn Kang

- **장세희**
  - ✅ **Yesterday:** Prepared demo planning materials
  - 🧵 **Today:** Review project deliverables, prepare demo planning
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Completed project feature testing
  - 🧵 **Today:** Work on project documentation
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Started reviewing team feature requirements
  - 🧵 **Today:** Review team feature requirements
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Reviewed app startup page requirements
  - 🧵 **Today:** Plan app startup page features
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Fixed authentication bugs
  - 🧵 **Today:** Test authentication features
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-10-28</b> <b>18:00-18:10</b> </summary>

Recorder: Sehee Jang

- **장세희**
  - ✅ **Yesterday:** Completed project feature development
  - 🧵 **Today:** Prepare demo planning materials
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Worked on project features
  - 🧵 **Today:** Complete project feature testing
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Reviewed requirements for team features
  - 🧵 **Today:** Start reviewing team feature requirements
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Worked on app startup page
  - 🧵 **Today:** Review app startup page requirements
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Completed authentication feature implementation
  - 🧵 **Today:** Fix authentication bugs
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-10-27</b> <b>18:00-18:10</b> </summary>

Recorder: ShuXian Chow

- **장세희**
  - ✅ **Yesterday:** Continued project feature development
  - 🧵 **Today:** Complete project feature development
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Worked on project tasks
  - 🧵 **Today:** Continue working on project features
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Prepared for team feature development
  - 🧵 **Today:** Review requirements for team features
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Started app startup page work
  - 🧵 **Today:** Continue working on app startup page
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Continued authentication feature work
  - 🧵 **Today:** Complete authentication feature implementation
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-10-26</b> <b>18:00-18:10</b> </summary>

Recorder: Sehee Jang
PM: Jonghyuk Ahn

- **장세희**
  - ✅ **Yesterday:** Worked on project features
  - 🧵 **Today:** Continue project feature development
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Completed project planning tasks
  - 🧵 **Today:** Work on project tasks
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Reviewed team management requirements
  - 🧵 **Today:** Prepare for team feature development
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Planned app startup page implementation
  - 🧵 **Today:** Start app startup page work
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Worked on authentication features
  - 🧵 **Today:** Continue authentication feature work
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-10-25</b> <b>18:00-18:10</b> </summary>

Recorder: Dongwan Ha

- **장세희**
  - ✅ **Yesterday:** Started project feature development
  - 🧵 **Today:** Work on project features
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Prepared project planning
  - 🧵 **Today:** Complete project planning tasks
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Analyzed team management features
  - 🧵 **Today:** Review team management requirements
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Reviewed app startup requirements
  - 🧵 **Today:** Plan app startup page implementation
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Continued authentication implementation
  - 🧵 **Today:** Work on authentication features
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-10-24</b> <b>18:00-18:10</b> </summary>

Recorder: SiOn Kang

- **장세희**
  - ✅ **Yesterday:** Completed project planning
  - 🧵 **Today:** Start project feature development
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Reviewed project requirements
  - 🧵 **Today:** Prepare project planning
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Started team management feature analysis
  - 🧵 **Today:** Analyze team management features
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Worked on app startup page design
  - 🧵 **Today:** Review app startup requirements
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Worked on authentication features
  - 🧵 **Today:** Continue authentication implementation
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-10-23</b> <b>18:00-18:10</b> </summary>

Recorder: Sehee Jang

- **장세희**
  - ✅ **Yesterday:** Prepared demo planning materials
  - 🧵 **Today:** Complete demo planning
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Reviewed project deliverables
  - 🧵 **Today:** Review demo requirements
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Reviewed team feature requirements
  - 🧵 **Today:** Start team management feature analysis
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Planned app startup page
  - 🧵 **Today:** Work on app startup page design
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Fixed authentication bugs
  - 🧵 **Today:** Work on authentication features
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-10-22</b> <b>18:00-18:10</b> </summary>

Recorder: ShuXian Chow

- **장세희**
  - ✅ **Yesterday:** Completed project wrap-up
  - 🧵 **Today:** Prepare demo planning materials
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Worked on project documentation
  - 🧵 **Today:** Review project deliverables
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Analyzed team feature requirements
  - 🧵 **Today:** Review team feature requirements
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Started app startup page planning
  - 🧵 **Today:** Plan app startup page
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Tested authentication flow
  - 🧵 **Today:** Fix authentication bugs
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-10-21</b> <b>18:00-18:10</b> </summary>
Focus: Progress Update

Recorder: Sehee Jang
PM: ShuXian Chow

- **장세희**
  - ✅ **Yesterday:** Completed project features
  - 🧵 **Today:** Complete project wrap-up, prepare for demo
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Worked on project tasks
  - 🧵 **Today:** Work on project documentation
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Reviewed team management requirements
  - 🧵 **Today:** Analyze team feature requirements
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Completed profile page work
  - 🧵 **Today:** Start app startup page planning
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Completed authentication implementation
  - 🧵 **Today:** Test authentication flow
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-10-20</b> <b>18:00-18:10</b> </summary>

Recorder: Dongwan Ha

- **장세희**
  - ✅ **Yesterday:** Continued project feature work
  - 🧵 **Today:** Complete project features
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Worked on project development
  - 🧵 **Today:** Continue working on project tasks
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Prepared team management planning
  - 🧵 **Today:** Review team management requirements
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Continued profile page implementation
  - 🧵 **Today:** Complete profile page work
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Worked on authentication features
  - 🧵 **Today:** Complete authentication implementation
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-10-19</b> <b>18:00-18:10</b> </summary>
Focus: Kickoff

Recorder: Sehee Jang
PM: ShuXian Chow

- **장세희**
  - ✅ **Yesterday:** Started project feature development
  - 🧵 **Today:** Continue project feature work
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Completed project planning
  - 🧵 **Today:** Work on project development
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Reviewed team feature specs
  - 🧵 **Today:** Prepare team management planning
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Started profile page implementation
  - 🧵 **Today:** Continue profile page implementation
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Continued authentication work
  - 🧵 **Today:** Work on authentication features
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-10-18</b> <b>18:00-18:10</b> </summary>

Recorder: Sehee Jang

- **장세희**
  - ✅ **Yesterday:** Completed project planning
  - 🧵 **Today:** Start project feature development
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Reviewed project requirements
  - 🧵 **Today:** Complete project planning
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Started team feature analysis
  - 🧵 **Today:** Review team feature specs
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Planned profile page features
  - 🧵 **Today:** Start profile page implementation
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Worked on authentication implementation
  - 🧵 **Today:** Continue authentication work
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-10-17</b> <b>18:00-18:10</b> </summary>

Recorder: ShuXian Chow

- **장세희**
  - ✅ **Yesterday:** Prepared project planning
  - 🧵 **Today:** Complete project planning
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Reviewed project deliverables
  - 🧵 **Today:** Review project requirements
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Reviewed team management requirements
  - 🧵 **Today:** Start team feature analysis
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Reviewed profile page requirements
  - 🧵 **Today:** Plan profile page features
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Fixed authentication issues
  - 🧵 **Today:** Work on authentication implementation
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-10-16</b> <b>18:00-18:10</b> </summary>

Recorder: SiOn Kang
PM: ShuXian Chow

- **장세희**
  - ✅ **Yesterday:** Completed project wrap-up
  - 🧵 **Today:** Prepare project planning
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Worked on project documentation
  - 🧵 **Today:** Review project deliverables
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Analyzed team feature requirements
  - 🧵 **Today:** Review team management requirements
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Started profile page planning
  - 🧵 **Today:** Review profile page requirements
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Tested authentication features
  - 🧵 **Today:** Fix authentication issues
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-10-15</b> <b>18:00-18:10</b> </summary>

Recorder: Dongwan Ha

- **장세희**
  - ✅ **Yesterday:** Worked on project features
  - 🧵 **Today:** Complete project wrap-up
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Continued project development
  - 🧵 **Today:** Work on project documentation
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Reviewed team feature specs
  - 🧵 **Today:** Analyze team feature requirements
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Planned profile page implementation
  - 🧵 **Today:** Start profile page planning
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Continued authentication work
  - 🧵 **Today:** Test authentication features
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-10-14</b> <b>18:00-18:10</b> </summary>
Focus: Project Progress

Recorder: SiOn Kang
PM: Sehee Jang

- **장세희**
  - ✅ **Yesterday:** Started project feature development
  - 🧵 **Today:** Continue working on project features
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Completed project planning
  - 🧵 **Today:** Continue project development
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Started team feature analysis
  - 🧵 **Today:** Review team feature specs
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Reviewed profile requirements
  - 🧵 **Today:** Plan profile page implementation
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Worked on authentication implementation
  - 🧵 **Today:** Continue authentication work
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-10-13</b> <b>18:00-18:10</b> </summary>

Recorder: SiOn Kang

- **장세희**
  - ✅ **Yesterday:** Completed project planning
  - 🧵 **Today:** Start project feature development
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Reviewed project requirements
  - 🧵 **Today:** Complete project planning
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Reviewed team management requirements
  - 🧵 **Today:** Start team feature analysis
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Planned profile page features
  - 🧵 **Today:** Review profile requirements
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Fixed authentication bugs
  - 🧵 **Today:** Work on authentication implementation
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-10-12</b> <b>18:00-18:10</b> </summary>

Recorder: Sehee Jang

- **장세희**
  - ✅ **Yesterday:** Prepared project planning materials
  - 🧵 **Today:** Complete project planning
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Reviewed project requirements
  - 🧵 **Today:** Review project requirements
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Analyzed team feature requirements
  - 🧵 **Today:** Review team management requirements
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Started profile page planning
  - 🧵 **Today:** Plan profile page features
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Tested authentication flow
  - 🧵 **Today:** Fix authentication bugs
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-10-11</b> <b>18:00-18:10</b> </summary>

Recorder: ShuXian Chow

- **장세희**
  - ✅ **Yesterday:** Completed project setup and planning
  - 🧵 **Today:** Prepare project planning materials
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Worked on project documentation
  - 🧵 **Today:** Review project requirements
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Reviewed team feature specs
  - 🧵 **Today:** Analyze team feature requirements
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Reviewed profile page requirements
  - 🧵 **Today:** Start profile page planning
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Completed authentication implementation
  - 🧵 **Today:** Test authentication flow
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-10-10</b> <b>18:00-18:10</b> </summary>

Recorder: SiOn Kang
PM: Sehee Jang

- **장세희**
  - ✅ **Yesterday:** Worked on project setup
  - 🧵 **Today:** Complete project setup and planning
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Started project documentation
  - 🧵 **Today:** Work on project documentation
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Started team feature review
  - 🧵 **Today:** Review team feature specs
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Planned profile page work
  - 🧵 **Today:** Review profile page requirements
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Worked on authentication features
  - 🧵 **Today:** Complete authentication implementation
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-10-09</b> <b>18:00-18:10</b> </summary>

Recorder: Dongwan Ha

- **장세희**
  - ✅ **Yesterday:** Started project setup
  - 🧵 **Today:** Continue working on project setup
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Prepared documentation materials
  - 🧵 **Today:** Start project documentation
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Reviewed team management requirements
  - 🧵 **Today:** Start team feature review
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Started profile page analysis
  - 🧵 **Today:** Plan profile page work
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Continued authentication work
  - 🧵 **Today:** Work on authentication features
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-10-08</b> <b>18:00-18:10</b> </summary>

Recorder: SiOn Kang

- **장세희**
  - ✅ **Yesterday:** Completed tool setup and development kickoff
  - 🧵 **Today:** Start project setup
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Worked on design deliverables
  - 🧵 **Today:** Prepare documentation materials
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Analyzed team feature requirements
  - 🧵 **Today:** Review team management requirements
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Planned app startup page
  - 🧵 **Today:** Start profile page analysis
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Worked on authentication setup
  - 🧵 **Today:** Continue authentication work
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-10-07</b> <b>18:00-18:10</b> </summary>
Focus: Project Progress

Recorder: SiOn Kang
PM: Sehee Jang

- **장세희**
  - ✅ **Yesterday:** Reviewed voting session requirements and started data model design
  - 🧵 **Today:** Design voting session architecture and start ViewModel implementation
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Completed demo deliverables review
  - 🧵 **Today:** Start user profile feature design and data model planning
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Completed team feature requirements analysis
  - 🧵 **Today:** Design team management UI mockups and data structure
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Completed app startup page implementation
  - 🧵 **Today:** Review profile requirements and plan profile management features
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Completed authentication feature testing and documentation
  - 🧵 **Today:** Plan backend API structure for profile and team features
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-10-06</b> <b>18:00-18:10</b> </summary>

Recorder: ShuXian Chow

- **장세희**
  - ✅ **Yesterday:** Prepared demo materials and updated documentation
  - 🧵 **Today:** Review voting session requirements, start data model design
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Worked on demo tasks
  - 🧵 **Today:** Complete demo deliverables review
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Started team feature analysis
  - 🧵 **Today:** Complete team feature requirements analysis
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Continued app startup page work
  - 🧵 **Today:** Complete app startup page implementation
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Completed authentication feature documentation
  - 🧵 **Today:** Complete authentication feature testing and documentation
  - ‼️ **Blockers:** None

</details>

---

<details open>
<summary>🗒 <b>2025-10-05</b> <b>18:00-18:10</b> </summary>
Focus: Kickoff

Recorder: SiOn Kang
PM: SiOn Kang

- **장세희**
  - ✅ **Yesterday:** Reviewed voting session requirements and prepared development plan
  - 🧵 **Today:** Start implementing Voting Session Page components and layout
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Completed design deliverables review
  - 🧵 **Today:** Continue working on design documentation and prepare for development
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Reviewed team management requirements
  - 🧵 **Today:** Start implementing My Teams Page components and data models
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Reviewed profile page requirements
  - 🧵 **Today:** Start implementing My Profile Page & App-Startup Page components
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Completed Forgot Password feature and tested full authentication flow
  - 🧵 **Today:** Prepare demo materials (implementation video + feature explanation). Update daily meeting logs for documentation.
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-10-04</b> <b>11:00-11:10</b></summary>

Recorder: Dongwan Ha

- **장세희**
  - ✅ **Yesterday:** Reviewed voting session requirements and prepared development plan
  - 🧵 **Today:** Start implementing Voting Session Page components and layout
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Completed design deliverables review
  - 🧵 **Today:** Continue working on design documentation and prepare for development
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Reviewed team management requirements
  - 🧵 **Today:** Start implementing My Teams Page components and data models
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Reviewed profile page requirements
  - 🧵 **Today:** Start implementing My Profile Page & App-Startup Page components
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Completed Firebase setup, create user, login and logout features 
  - 🧵 **Today:** Implement Forgot Password (send password reset link) and tested full authentication flow
  - ‼️ **Blockers:** None

</details>

---

<details>
<summary>🗒 <b>2025-10-03</b> <b>10:00-10:10</b></summary>

Recorder: SiOn Kang

- **장세희**
  - ✅ **Yesterday:** Reviewed voting session requirements and prepared development plan
  - 🧵 **Today:** Start implementing Voting Session Page components and layout
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Completed design deliverables review
  - 🧵 **Today:** Continue working on design documentation and prepare for development
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Reviewed team management requirements
  - 🧵 **Today:** Start implementing My Teams Page components and data models
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Reviewed profile page requirements
  - 🧵 **Today:** Start implementing My Profile Page & App-Startup Page components
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Set up Firebase project and initialized Authentication module
  - 🧵 **Today:** Implement Create New User, Login and Logout functions
  - ‼️ **Blockers:** None

</details>

---

<details open>
<summary>🗒 <b>2025-10-02</b> <b>15:15-15:25</b></summary>
Focus: Tool Setup and Development Kickoff

Recorder: Jonghyuk Ahn

- **장세희**
  - ✅ **Yesterday:** Reviewed voting session requirements and prepared for development
  - 🧵 **Today:** Start implementing Voting Session Page, set up project structure
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Completed Wireframe (P4) and Class Diagram (P5) review
  - 🧵 **Today:** Finalize design deliverables, prepare for development phase
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Reviewed team management requirements
  - 🧵 **Today:** Start implementing My Teams Page, set up repository structure
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Completed app design review
  - 🧵 **Today:** Start implementing My Profile Page & App-Startup Page
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Finalized GitHub Management workflow using GitKraken
  - 🧵 **Today:** Start implementing User Authentication, Login, Logout features
  - ‼️ **Blockers:** None

</details>

---

<details open>
<summary>🗒 <b>2025-09-30</b> <b>15:15-15:25</b></summary>
Focus: Finalizing Design Deliverables & Preparing for Development

Recorder: ShuXian Chow

- **장세희**
  - ✅ **Yesterday:** Worked on voting session wireframe design
  - 🧵 **Today:** Review and refine User Story, Wireframe, and Class Diagram for voting features
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Continued working on design deliverables
  - 🧵 **Today:** Finalize Wireframe (P4) and Class Diagram (P5), verify component relationships
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Worked on team management design
  - 🧵 **Today:** Review team feature wireframes and verify consistency with overall design
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Worked on profile page design
  - 🧵 **Today:** Review profile and app startup page designs, verify feature consistency
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Worked on authentication flow design
  - 🧵 **Today:** Review authentication wireframes, confirm relationships between app components
  - ‼️ **Blockers:** None

</details>

---

<details open>
<summary>🗒 <b>2025-09-27</b> <b>11:00-11:10</b></summary>
Focus: Collaborative Design Phase

Recorder: Sehee Jang

- **장세희**
  - ✅ **Yesterday:** Created initial voting session wireframe drafts
  - 🧵 **Today:** Refine voting session designs through team discussion
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Created initial wireframe and class diagram drafts
  - 🧵 **Today:** Refine design drafts together, transition to structured design phase
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Created initial team management wireframe drafts
  - 🧵 **Today:** Refine team feature designs through collaborative discussion
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Created initial profile page wireframe drafts
  - 🧵 **Today:** Refine profile designs through team feedback
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Created initial authentication flow wireframe drafts
  - 🧵 **Today:** Refine authentication designs, contribute to structured design phase
  - ‼️ **Blockers:** None

</details>

---

<details open>
<summary>🗒 <b>2025-09-26</b> <b>12:00-12:10</b></summary>
Focus: Collaborative Design Phase

Recorder: Dongwan Ha

- **장세희**
  - ✅ **Yesterday:** Started working on voting session user story
  - 🧵 **Today:** Continue working on User Story and Wireframe for voting features
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Started working on overall wireframe and class diagrams
  - 🧵 **Today:** Continue working on User Story, Wireframe, and Class Diagrams
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Started working on team management user story
  - 🧵 **Today:** Continue working on User Story and Wireframe for team features
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Started working on profile page user story
  - 🧵 **Today:** Continue working on User Story and Wireframe for profile features
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Started working on authentication user story
  - 🧵 **Today:** Continue working on User Story and Wireframe for authentication features
  - ‼️ **Blockers:** None

</details>

---

<details open>
<summary>🗒 <b>2025-09-25</b> <b>15:15-15:25</b></summary>
Focus: Collaborative Design Phase

Recorder: SiOn Kang

- **장세희**
  - ✅ **Yesterday:** Reviewed voting session requirements
  - 🧵 **Today:** Share ideas for User Story, Wireframe, and Class Diagrams for voting features
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Reviewed overall project requirements
  - 🧵 **Today:** Share ideas for User Story, Wireframe, and Class Diagrams
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Reviewed team management requirements
  - 🧵 **Today:** Share ideas for User Story, Wireframe, and Class Diagrams for team features
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Reviewed profile page requirements
  - 🧵 **Today:** Share ideas for User Story, Wireframe, and Class Diagrams for profile features
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Reviewed authentication requirements
  - 🧵 **Today:** Share ideas for User Story, Wireframe, and Class Diagrams for authentication features
  - ‼️ **Blockers:** None

</details>

---

<details open>
<summary>🗒 <b>2025-09-24</b> <b>12:00-12:10</b></summary>
Focus: Initial discussion on app features

Recorder: SiOn Kang

- **장세희**
  - ✅ **Yesterday:** Reviewed project requirements and voting session specifications
  - 🧵 **Today:** Clarify scope for User Story (P3), Wireframe (P4), and Class Diagram (P5) for voting features
  - ‼️ **Blockers:** None

- **강시온**
  - ✅ **Yesterday:** Reviewed project requirements
  - 🧵 **Today:** Clarify scope for upcoming deliverables: User Story (P3), Wireframe (P4), Class Diagram (P5)
  - ‼️ **Blockers:** None

- **하동완**
  - ✅ **Yesterday:** Reviewed project requirements and team management specifications
  - 🧵 **Today:** Clarify scope for User Story (P3), Wireframe (P4), and Class Diagram (P5) for team features
  - ‼️ **Blockers:** None

- **안종혁**
  - ✅ **Yesterday:** Reviewed project requirements and profile specifications
  - 🧵 **Today:** Clarify scope for User Story (P3), Wireframe (P4), and Class Diagram (P5) for profile features
  - ‼️ **Blockers:** None

- **쉬슈잔**
  - ✅ **Yesterday:** Reviewed project requirements and authentication specifications
  - 🧵 **Today:** Clarify scope for User Story (P3), Wireframe (P4), and Class Diagram (P5) for authentication features
  - ‼️ **Blockers:** None

</details>

