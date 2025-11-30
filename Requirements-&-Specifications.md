# 1. Document Revision History
* v1.0 (2025-10-02) Added User Story.
* v1.1 (2025-10-05) Linked images with project assets
* v1.2 (2025-10-14) Updated user story.
* v2.0 (2025-10-19) Rewrote acceptance criteria in user story.
* v3.0 (2025-11-02) Updated UI Wireframe.
* v4.0 (2025-11-30) Finalize.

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
![Competitive Landscape](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-05/main/docs/comp_land.png)

This matrix compares Veato with three common solution categories: General Finders (Naver/Kakao Maps), Food Delivery Apps (Baemin/Coupang Eats), and Poll/Decision Tools (Kakao Polls/Google Forms).

Legend: ✅ strong support · ⚠️ partial/indirect · ❌ not supported.

* **General Finders**: restaurant discovery and reviews; optimized for places.

* **Food Delivery Apps**: ordering; optimized for fulfillment.

* **Poll/Decision Tools**: generic voting; optimized for collecting responses.

* **Veato**: end-to-end group meal selection; optimized for safety + fairness + speed.

# 5. Functional Requirements
## 5.1 User Stories

### I. User Authentication

**Story**  
As a new user, I want to create an account with an ID and password so that I can securely access and personalize my experience.

**Acceptance Criteria**

**AC-AUTH-01: Register with ID/PW (happy path)**  
- **Given** an unauthenticated user on the register screen  
- **When** they submit a unique `username` and a valid `password` (≥8 chars, includes letter and number)  
- **Then** the server returns `201 Created` with a user id,  
- **And** the client stores an auth token in secure storage and navigates to the app's landing page.

**AC-AUTH-02: Register with duplicate username (error)**  
- **Given** an unauthenticated user on the register screen  
- **When** they submit a `username` that already exists  
- **Then** the server returns `409 Conflict` with message “username taken”,  
- **And** the register form highlights the `username` field.

**AC-AUTH-03: Login (happy path)**  
- **Given** a registered user on the login screen  
- **When** they submit correct credentials  
- **Then** the server returns `200 OK` with an auth token,  
- **And** the client stores it, and shows the landing page.

**AC-AUTH-04: Login (invalid credentials)**  
- **Given** a registered user on the login screen  
- **When** they submit an incorrect password  
- **Then** the server returns `401 Unauthorized`  
- **And** shows an inline error “incorrect ID or password”.

**AC-AUTH-05: Google login**  
- **Given** the login screen is displayed  
- **When** the user taps “Continue with Google” and completes the provider consent  
- **Then** the app exchanges the provider token for an app token (`200 OK`),  
- **And** proceeds as in AC-AUTH-03.

**AC-AUTH-06: Logout**  
- **Given** an authenticated session  
- **When** the user taps “Logout” in the profile page 
- **Then** the auth token is cleared from secure storage,  
- **And** the login screen is displayed.
 

---

### II. Smart Food Profile Setup (First Startup)

**Story**  
As a user, I want to input my restrictions and preferences on first use so that the system can generate suitable recommendations.

**Acceptance Criteria**

**AC-PROFILE-01: Two-step onboarding**  
- **Given** a first-time user  
- **When** they complete Step 1 “Hard Constraints” (allergies, dietary restrictions, unwanted ingredients) and Step 2 “Soft Constraints” (favorite cuisines, spice preference) in order  
- **Then** onboarding is marked complete and a profile object is persisted locally and and on the backend.

**AC-PROFILE-02: Hard constraints always enforced**  
- **Given** a profile with e.g. `allergy=peanut` and `dietary_restriction=vegetarian`  
- **When** the server generates candidate menus  
- **Then** no candidate contains peanuts or non-vegetarian menus.

**AC-PROFILE-03: Soft constraints affect ranking**  
- **Given** a profile with e.g. `cuisine=Korean,Japanese`, `spice=low`  
- **When** candidates are ranked  
- **Then** `Korean`, 'Japanese', and `low spice` menus are placed above non-matches,  
- **And** no soft constraints can cause a hard constraint violation.


---

### III. Updating Profile Information & Hard Constraints (My Profile)

**Story**  
As a user, I want to view and edit my profile so that changes reflect in recommendations.

**Acceptance Criteria**

**AC-PROFILE-UPDATE-01: Edit & immediate effect**  
- **Given** an existing profile  
- **When** the user updates any profile element (profile picture, full name, username) and/or hard constraint and taps “Save”  
- **Then** the server persists the update(`200 OK`)  
- **And** the UI reflects the saved values on return to **My Profile**.


---

### IV. Team Creation and Management (My Teams)

**Story**  
As a user, I want to create a team and manage members and basic team settings.

**Acceptance Criteria**

**AC-TEAM-01: Create Team (modal on My Teams)**
- **Given** the user is on **My Teams**
- **When** they open **Create Team**, enter a **non-empty** team name, and submit
- **Then** the server returns `201 Created` with `team_id`
- **And** the new team appears in the list.

**AC-TEAM-02: Add Member by Email**
- **Given** **Team Details** is open
- **When** the leader enters a **registered email** and taps **Add**
- **Then** the member is added (`200 OK`) and appears in the list.

**AC-TEAM-03: Member List (roles & identity)**
- **Given** **Team Details** is open
- **When** members are displayed
- **Then** the team leader shows a **“Leader”** badge
- **And** the current user shows a **“You”** badge.

**AC-TEAM-04: Remove Member (leader only, double confirm)**
- **Given** the leader is viewing **Team Details**
- **When** they tap the **trash** icon on a member and confirm through a **two-step** safety prompt
- **Then** the member is removed (`200 OK`) and the list updates.

**AC-TEAM-05: Leave Team (confirm)**
- **Given** **Team Details** is open
- **When** a user taps **Leave Team** and confirms
- **Then** they are removed from the team and the team disappears from **My Teams**.

**AC-TEAM-06: Edit Team Name (leader only)**
- **Given** the leader is on **Team Details**
- **When** they update the team name and save
- **Then** the change persists (`200 OK`) and is reflected on **My Teams** and **Team Details**.

**AC-TEAM-07: Permissions Enforcement**
- **Given** a non-leader member
- **When** they attempt leader actions (add/remove member, rename team)
- **Then** those controls are disabled and unauthorized requests are rejected (`403 Forbidden`).

**AC-TEAM-08: Navigation & Refresh**
- **Given** the user navigates between **My Teams** and **Team Details**
- **When** members are added/removed or the user leaves a team
- **Then** **My Teams** reflects the latest state and the bottom navigation remains visible.
 
---

**NEEDS FIXING FROM HERE!!!**

**WE NEED TO ADD UPDATING SOFT CONSTRAINTS IN MY PREFERENCES PAGE, VOTING SESSION, AND NOTIFICATION**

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
