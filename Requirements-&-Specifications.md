# 1. Document Revision History
* v1.4 (2025-11-02) Updated UI Wireframe
* v1.3 (2025-10-19) Rewrote acceptance criteria in user story.
* v1.2 (2025-10-14) Updated user story.
* v1.1 (2025-10-05) Linked images with project assets
* v1.0 (2025-10-02) Added user story.

# 2. Project Abstract
**Veato** is a group meal decision assistant that removes the “what should we eat?” friction by cleanly separating **hard constraints** from **soft constraints** and by pairing a curated food database with an LLM-driven ranker. In a team voting session, Veato first hard-filters the menu catalog using each participant’s allergies, dietary restrictions (e.g., vegetarian, halal, gluten-free), and unwanted ingredients so that only safe, acceptable items remain. From this feasible set, the LLM then ranks menus using group soft preferences—favorite cuisines and spice preference—along with an optional occasion note (e.g., “high protein,” “kid-friendly,” “delivery-friendly”).

Voting runs in two phases. **Phase 1** presents the Top-5 ranked menus; each voter may veto one item, which is immediately replaced with the next-best candidate to keep five choices available. When all voters lock in their votes or the timer expires, **Phase 2** narrows to the Top-3 and each voter selects one final choice. The result is a recommended menu that is safe (no hard-rule violations) and well-matched to the group’s current tastes and context.


# 3. Customer
Primary audience: small groups who want a fast, fair way to choose what to eat together. They value safety (no hard constraint violations), speed (decision in under 5 minutes), and fairness (everyone gets a say).

e.g.)
* Friends/Roommates: weeknight lunch/dinner, late-night delivery, weekend meetups — avoid endless “what about…?” loops.

* Students/Clubs: post-class meals or hackathon nights — time-boxed decisions with varied diets.

* Families: parents + kids or multi-generational households — kid-friendly and/or elderly-friendly options available.

* Work micro-teams: office lunch or overtime dinners — quick consensus without derailing schedules.

* Mixed-diet groups: at least one member has allergies/celiac/religious rules — confidence that suggestions never violate hard constraints.

# 4. Competitive Landscape
| Feature / App                                       | General Food Finders | Polling Tools | **Veato (This App)** |
| --------------------------------------------------- | -------------------- | ------------- | -------------------- |
| Constraint-first filtering (allergy/budget veto)    | Limited              | None          | **Yes**              |
| Soft-preference aggregation (weighted Borda + veto) | No                   | No            | **Yes**              |
| Team creation & invite link/code                    | Some                 | Yes           | **Yes**              |
| Top-5 auto-proposal for polls                       | No                   | No            | **Yes**              |
| Explainability (“why this?”)                        | Rare                 | No            | **Yes**              |
| Learning from logs (online updates)                 | Rare                 | No            | **Yes**              |
| Privacy controls (hide items, delete/export)        | Varies               | No            | **Yes**              |


# 5. Functional Requirements
## User Stories

### I. User Authentication

**Story**  
As a new user, I want to create an account with an ID and password so that I can securely access and personalize my experience.

**Acceptance Criteria**

**AC-AUTH-01: Register with ID/PW (happy path)**  
- **Given** an unauthenticated user on the register screen  
- **When** they submit a unique `username` and a valid `password` (≥8 chars, includes letter and number)  
- **Then** the server returns `201 Created` with a user id,  
- **And** the client navigates to the main screen while storing an auth token in secure storage.

**AC-AUTH-02: Register with duplicate username (error)**  
- **Given** an unauthenticated user on the register screen  
- **When** they submit a `username` that already exists  
- **Then** the server returns `409 Conflict` with message “username taken”,  
- **And** the register form highlights the `username` field.

**AC-AUTH-03: Login (happy path)**  
- **Given** a registered user on the login screen  
- **When** they submit correct credentials  
- **Then** the server returns `200 OK` with an auth token,  
- **And** the client stores the token and shows the main screen.

**AC-AUTH-04: Login (invalid credentials)**  
- **Given** a registered user on the login screen  
- **When** they submit an incorrect password  
- **Then** the server returns `401 Unauthorized`  
- **And** an inline error “incorrect ID or password” is shown.

**AC-AUTH-05: Social login (Google)**  
- **Given** the login screen is displayed  
- **When** the user taps “Continue with Google” and completes the provider consent  
- **Then** the app receives a provider token, exchanges it for an app auth token (`200 OK`),  
- **And** proceeds as in AC-AUTH-03.

**AC-AUTH-06: Logout**  
- **Given** an authenticated session  
- **When** the user taps “Logout”  
- **Then** the auth token is cleared from secure storage,  
- **And** the login screen is displayed.
 

---

### II. Smart Food Profile Setup (First Startup)

**Story**  
As a user, I want to input my restrictions and preferences on first use so that the system can generate suitable recommendations.

**Acceptance Criteria**

**AC-PROFILE-01: Two-step onboarding**  
- **Given** a first-time user  
- **When** they complete Step 1 “Hard Constraints” and Step 2 “Soft Preferences” in order  
- **Then** onboarding is marked complete and a profile object is persisted locally and remotely.

**AC-PROFILE-02: Hard constraints always enforced**  
- **Given** a profile with `allergy=peanut` and `diet=vegetarian`  
- **When** the server generates candidate menus  
- **Then** no candidate includes peanuts or non-vegetarian items.

**AC-PROFILE-03: Soft preferences affect ranking**  
- **Given** a profile with `cuisine=Korean:high`, `spice=low`  
- **When** candidates are ranked  
- **Then** items matching `Korean` and `low spice` appear above non-matching items,  
- **And** no soft preference can cause a hard constraint to be violated.

**AC-PROFILE-04: Category sampling & rating initialization**  
- **Given** the user selected ≥3 preferred categories  
- **When** the system presents ~10 sample items uniformly from those categories  
- **Then** the user can rate each as `good / so-so / bad`,  
- **And** an initial preference vector is stored and used in the next recommendation.  

---

### III. Updating Food Profiles

**Story**  
As a user, I want to view and edit my food profile so that changes reflect in recommendations.

**Acceptance Criteria**

**AC-PROFILE-UPDATE-01: Edit & immediate effect**  
- **Given** an existing profile  
- **When** the user updates any constraint or preference and taps “Save”  
- **Then** the profile update is persisted (`200 OK`)  
- **And** the next candidate generation uses the updated profile.

**AC-PROFILE-UPDATE-02: Delete profile**  
- **Given** an existing profile  
- **When** the user taps “Delete Profile” and confirms  
- **Then** local cache is cleared and the backend marks the profile as deleted,  
- **And** onboarding is shown on next app open.


---

### IV. Voting Session & Team Recommendation

**Story**  
As a team leader, I want to create a team and run a voting session so that members can choose a menu that satisfies everyone.

**Acceptance Criteria**

**AC-VOTE-01: Team creation**  
- **Given** an authenticated leader on “Create Team”  
- **When** they enter a team name (non-empty) and optional password and submit  
- **Then** the server returns `201 Created` with `team_id`  
- **And** an invitation link is generated and shareable.

**AC-VOTE-02: Join via invitation**  
- **Given** a valid invitation link  
- **When** a user opens it while authenticated  
- **Then** the server adds the user to the team (`200 OK`)  
- **And** the team appears in their Team List.

**AC-VOTE-03: Candidate generation (5 items)**  
- **Given** a team with N participants (N≥3) selected for today’s session  
- **When** the leader taps “Start Session”  
- **Then** the server proposes **5** candidates using each participant’s profile and hard constraints.

**AC-VOTE-04: Veto round (1 per user, anonymous)**  
- **Given** 5 candidates are visible  
- **When** each participant optionally casts up to **1** veto  
- **Then** any item with ≥1 veto is removed,  
- **And** it is replaced by the next best candidate (respecting constraints) until **5** items are restored.

**AC-VOTE-05: Locking the Final 5**  
- **Given** the post-veto list of 5 candidates  
- **When** all participants press “OK with this 5” **or** **T=15s** expires  
- **Then** the 5 candidates are locked and move to final ranking.

**AC-VOTE-06: Final ranking vote (Top-2)**  
- **Given** the locked 5 candidates  
- **When** each participant selects **Top-2** preferences  
- **Then** the server aggregates them into a ranked list (weighted Borda + veto rule),  
- **And** ties are broken by the documented tie-breaker (deterministic).

**AC-VOTE-07: Outcome & logging**  
- **Given** the ranked list is computed  
- **When** the leader confirms the actually eaten item  
- **Then** the result is shown to all members,  
- **And** team/individual models are updated with the outcome log.
 
---

### V. Menu Logging

**Story**  
As a user, I want to log meals quickly so that I can keep a simple record.

**Acceptance Criteria**

**AC-LOG-01: Category mapping**  
- **Given** a free-text search like “치즈김밥”  
- **When** the user logs it  
- **Then** it maps to a known category (e.g., “김밥”) and stores both raw text and category.

**AC-LOG-02: Optional details**  
- **Given** the logging form  
- **When** the user submits with or without rating/notes  
- **Then** the entry is saved successfully in both cases.

**AC-LOG-03: Exclude desserts/drinks from suggestions**  
- **Given** the suggestion list  
- **When** the user types a query  
- **Then** dessert/drink items are not included in autosuggestions.


---

### VI. Team Management

**Story**  
As a user, I want to manage the teams I belong to so that my list stays relevant.

**Acceptance Criteria**

**AC-TEAM-01: Team list ordering**  
- **Given** the user belongs to multiple teams  
- **When** the team list loads  
- **Then** teams are sorted by **most recent activity** descending.

**AC-TEAM-02: View team details**  
- **Given** the team list  
- **When** the user selects a team  
- **Then** member list and recent sessions are displayed.

**AC-TEAM-03: Leave team**  
- **Given** the user is a member of team X  
- **When** they choose “Leave Team” and confirm  
- **Then** team X disappears from their list, notifications stop, and they no longer appear in X’s member list,  
- **And** they can rejoin later via a valid invitation.

---

### VII. Member Directory (Within Team)

**Story**  
As a team member, I want to see who is in my team.

**Acceptance Criteria**

**AC-MEMBER-01: Real-time updates**  
- **Given** the member directory view  
- **When** a member joins or leaves  
- **Then** the list updates within **3 seconds**.

**AC-MEMBER-02: Identity display**  
- **Given** the member directory view  
- **When** it renders  
- **Then** each member shows `username` and avatar (if available).

---

### VIII. Session Participation Control

**Story**  
As a leader, I want to exclude non-participants from today’s session.

**Acceptance Criteria**

**AC-PARTICIPANT-01: Toggle participants**  
- **Given** the pre-session screen  
- **When** the leader toggles a member to “excluded”  
- **Then** that member does not receive session notifications,  
- **And** they are excluded from candidate generation and voting tallies.

---

### IX. Push Notifications (Future Feature)

**Story**  
As a user, I want push alerts for session start and finalization.

**Acceptance Criteria**

**AC-PUSH-01: Session start**  
- **Given** a user has notifications enabled  
- **When** a team they belong to starts a session  
- **Then** they receive a push notification.

**AC-PUSH-02: Final result**  
- **Given** notifications enabled  
- **When** a session ends with a chosen menu  
- **Then** they receive a push notification with the result.

**AC-PUSH-03: Settings**  
- **Given** app settings  
- **When** the user disables notifications  
- **Then** no push is delivered thereafter. 

---

### X. Menu Explanations

**Story**  
As a user, I want explanations for recommendations.

**Acceptance Criteria**

**AC-EXPLAIN-01: Show aggregated reasons**  
- **Given** a recommended item in list or detail  
- **When** explanations are displayed  
- **Then** they highlight matched attributes (e.g., “4/5 prefer Korean; fits budget”),  
- **And** no individual’s sensitive data is shown.

---

### XI. In-App Consensus View

**Story**  
As a team member, I want to see the final choice and ranking later.

**Acceptance Criteria**

**AC-CONSENSUS-01: Summary page**  
- **Given** a finished session  
- **When** any member opens the session summary  
- **Then** the final chosen item and the full ranked list are displayed,  
- **And** the outcome persists for later review and model updates.

# 6. Non-functional Requirements:
| Non-functional requirement | Details |
|---|---|
| Performance | The system should return a Top-5 recommendation and render poll UIs quickly, with typical group decisions completed within about 2 minutes for teams of up to five members. |
| Reliability & availability | Poll creation, voting, and notifications should be idempotent and resilient to retries. |
| Usability & accessibility | Interactions should be one-tap where possible with clear “why” explanations, readable text, and accessible labels and touch targets that meet common mobile accessibility guidelines. |
| Design consistency | Screens should follow consistent patterns for polling and explanations, use a shared component library, and avoid visual drift across views and releases. |


# 7. User Interface Requirements
## 7.1 Workflow 
![Workflow](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-05/main/docs/Workflow.png)

## 7.2 UI Wireframe
![UI Wireframe](https://github.com/user-attachments/assets/0acca512-3a0b-4694-b260-99691bee7b5e)
