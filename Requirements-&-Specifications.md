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
- **When** they open the **Create Team** modal and enter a **non-empty** team name (trimmed)
- **Then** the server returns `201 Created` with `team_id`
- **And** the new team card appears at the top of the list.

**AC-TEAM-02: Invite link generation & share**
- **Given** a team has been created
- **When** the user taps **Invite**
- **Then** an invitation link is generated (deep link containing `team_id`/token) and share options are shown.

**AC-TEAM-03: Join via invitation**
- **Given** a valid invitation link
- **When** an authenticated user opens it
- **Then** the server adds the user to the team (`200 OK`)
- **And** the team card appears in their **My Teams** list.

**AC-TEAM-04: Team list layout & sorting**
- **Given** the user belongs to ≥1 teams
- **When** **My Teams** loads
- **Then** team cards show **name**, **member count**, **last meal poll** (or “None”), and an **Active Poll indicator** (green=active, red=inactive)
- **And** teams are sorted by **most recent activity** (desc).

**AC-TEAM-05: Open Team Details**
- **Given** **My Teams** is visible
- **When** the user taps a team card
- **Then** the **Team Details** page opens showing a **Leave Team** button (top-right), **Start New Poll** button, and a **Members** section.

**AC-TEAM-06: Member list display (roles & identity)**
- **Given** **Team Details** is open
- **When** members are rendered
- **Then** each row shows **avatar (if any)**, **username**, a **Leader** badge for the owner, and a **“You”** chip for the current user.

**AC-TEAM-07: Real-time member updates**
- **Given** **Team Details** is open
- **When** any member is added/removed from another client
- **Then** the list reflects the change within **≤3 seconds**.

**AC-TEAM-08: Add member (leader only)**
- **Given** the current user is the team leader
- **When** they enter a valid identifier and tap **Add**
- **Then** the server adds the member (`200 OK`)
- **And** the member appears in the list.

**AC-TEAM-09: Remove member (leader only, confirm)**
- **Given** the current user is the team leader
- **When** they tap **Remove** on a member and confirm
- **Then** the member is removed (`200 OK`)
- **And** the list updates accordingly.

**AC-TEAM-10: Leave Team (confirm & cleanup)**
- **Given** **Team Details** is open
- **When** the user taps **Leave Team** and confirms in a safety modal
- **Then** they are removed from the team, the team card disappears from **My Teams**, and they stop receiving notifications for that team.
- **And** if the user is the **only member**, the team is auto-archived.

**AC-TEAM-11: Edit team name (leader only)**
- **Given** the current user is the team leader
- **When** they update the team name and save
- **Then** the server persists the change (`200 OK`)
- **And** the new name is reflected on **Team Details** and the **My Teams** card.

**AC-TEAM-12: Permissions enforcement**
- **Given** a non-leader member
- **When** they attempt leader actions (add/remove member, rename team)
- **Then** the UI disables those controls and the API rejects unauthorized requests with `403 Forbidden`.

**AC-TEAM-13: Empty & error states**
- **Given** a team has **0 other members**
- **When** **Team Details** opens
- **Then** an empty state prompts to **Invite members**.
- **And** network/API errors surface inline with retry.

**AC-TEAM-14: Navigation consistency**
- **Given** any team screen is open
- **When** navigating back or leaving a team
- **Then** the bottom navigation bar remains visible and **My Teams** refreshes to reflect the latest membership.
 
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
