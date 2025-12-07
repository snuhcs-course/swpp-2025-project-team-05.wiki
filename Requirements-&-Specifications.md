# 1. Document Revision History
* v1.0 (2025-10-02) Added User Story.
* v1.1 (2025-10-05) Linked images with project assets
* v1.2 (2025-10-14) Updated user story.
* v2.0 (2025-10-19) Rewrote acceptance criteria in user story.
* v3.0 (2025-11-02) Updated UI Wireframe.
* v4.0 (2025-11-30) Finalize.
* v5.0 (2025-12-07) Updated UI Wireframe.

# 2. Project Abstract
**Veato** is a group meal decision assistant that removes the “what should we eat?” friction by cleanly separating **hard constraints** from **soft constraints** and by pairing a curated food database with an LLM-driven ranker. In a team voting session, Veato first hard-filters the menu catalog using each participant’s allergies, dietary restrictions (e.g., vegetarian, halal, gluten-free), and unwanted ingredients so that only safe, acceptable items remain. From this feasible set, the LLM then ranks menus using group soft preferences—favorite cuisines and spice preference—along with an optional occasion note (e.g., “high protein,” “kid-friendly,” “delivery-friendly”).

Voting runs in two phases. **Phase 1** presents the Top-5 ranked menus; each voter may anonymously veto one item, which is immediately replaced with the next-best candidate to keep five choices available. When all voters lock in their votes or the timer expires, **Phase 2** narrows to the Top-3 and each voter selects one final choice. The result is a recommended menu that is safe (no hard-rule violations) and well-matched to the group’s current tastes and context.


# 3. Customer
Primary audience: small groups who want a fast, fair way to choose what to eat together. They value safety (no hard constraint violations), speed (decision in under 5 minutes), and fairness (everyone gets a say).

e.g.)
* Friends/Roommates: weeknight lunch/dinner, late-night delivery, weekend meetups — avoid endless “what about…?” loops.

* Students/Clubs: post-class meals or hackathon nights — time-boxed decisions with varied diets.

* Families: parents + kids or multi-generational households — kid-friendly and/or elderly-friendly options available.

* Work micro-teams: office lunch or overtime dinners — quick consensus without derailing schedules.

* Mixed-diet groups: at least one member has allergies/celiac/religious rules — confidence that suggestions never violate hard constraints.

# 4. Competitive Landscape
![Competitive Landscape](https://github.com/user-attachments/assets/5f9d95d8-019e-48d1-8174-4b519328415c)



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
As a new or returning user, I want to authenticate with Veato so that my personalized data and teams stay secure.

**Acceptance Criteria**

**AC-AUTH-01: Email registration (happy path)**  
- **Given** an unauthenticated user on the Register screen  
- **When** they enter a full name, a unique username (3–20 lowercase letters/numbers/underscore), a valid email, a password ≥6 characters, confirm the password, and tap **Create Account**  
- **Then** Firebase Auth creates the account, a Firestore profile + username reservation document is written atomically,  
- **And** the app navigates directly to the onboarding flow.

**AC-AUTH-02: Username or email already taken**  
- **Given** the Register screen  
- **When** the username is already reserved or Firebase reports the email is in use  
- **Then** the transaction fails, Firebase cleans up the temporary account,  
- **And** the user sees a toast such as “Username already taken” or “Email already in use” without leaving the screen.

**AC-AUTH-03: Email / password login**  
- **Given** a registered user on the Login screen  
- **When** they submit correct credentials  
- **Then** the app signs them in with Firebase, checks the onboarding flag in Firestore,  
- **And** routes them either to onboarding (if incomplete) or to **My Teams**.

**AC-AUTH-04: Invalid login or malformed email**  
- **Given** the Login screen  
- **When** the password is wrong or the email is malformed  
- **Then** Firebase returns an error and the UI shows the inline toast “The supplied auth credential is incorrect, malformed or has expired”,  
- **And** the user remains on the Login screen with inputs intact.

**AC-AUTH-05: Google Sign-In**  
- **Given** the Login screen  
- **When** the user taps **Continue with Google**, completes the provider consent, and Google returns an ID token  
- **Then** the app exchanges that token via `GoogleAuthProvider`, signs the user into Firebase,  
- **And** proceeds with the same onboarding-completion check as AC-AUTH-03.

**AC-AUTH-06: Forgot password**  
- **Given** the Login screen  
- **When** the user enters a valid email and taps **Forgot password?**  
- **Then** Firebase sends a reset email and the UI shows “Reset link has been sent if registered”; no additional information about account existence is leaked.

**AC-AUTH-07: Logout from Profile**  
- **Given** an authenticated session on **My Profile**  
- **When** the user taps **Log Out**  
- **Then** `FirebaseAuth.signOut()` is called, the back stack is cleared,  
- **And** the Login screen is displayed.

---

### II. Smart Food Profile Setup (First Startup)

**Story**  
As a first-time user, I want to input my dietary restrictions, allergies, ingredients to avoid, favorite cuisines, and spice preference so that Veato only recommends safe, relevant menus.

**Acceptance Criteria**

**AC-ONBOARD-01: Guided multi-step flow**  
- **Given** a first-time user that has just signed in  
- **When** they progress through Welcome → Dietary Restrictions → Allergies → Avoid Ingredients → Favorite Cuisines → Spice Preference → Summary  
- **Then** each step persists its selections into the in-memory draft,  
- **And** tapping **Complete Setup** writes the full profile to Firestore with `onboardingCompleted = true`.

**AC-ONBOARD-02: Hard constraints enforced everywhere**  
- **Given** a profile that marks e.g. `Vegetarian`, `Halal`, and `Allergy = Peanut`  
- **When** the backend prepares poll candidates for that user’s teams  
- **Then** no candidate surfaced in any poll or recommendation violates those hard constraints.

**AC-ONBOARD-03: Soft preferences drive ranking only**  
- **Given** a profile with favorite cuisines `[Korean, Japanese]` and `Spice = Low`  
- **When** Veato ranks menus during poll creation  
- **Then** Korean/Japanese and low-spice menus are promoted ahead of others,  
- **And** those soft signals never override the hard-rule filter from AC-ONBOARD-02.

---

### III. Updating Profile Information & Hard Constraints (My Profile)

**Story**  
As a returning user, I want to review and edit my account info and hard constraints so that future polls keep reflecting my latest requirements.

**Acceptance Criteria**

**AC-PROFILE-UPDATE-01: Toggle edit, update, and persist**  
- **Given** the **My Profile** screen showing photo, full name, username, dietary restrictions, allergies, and ingredients to avoid  
- **When** the user toggles **Edit**, changes any of those fields, and taps **Save**  
- **Then** the ViewModel writes the updated profile to Firestore and local DataStore,  
- **And** the screen returns to read-only mode with the saved values displayed.

**AC-PROFILE-UPDATE-02: Cancel edit restores previous values**  
- **Given** the user is editing their profile  
- **When** they tap the close icon instead of Save  
- **Then** the changes are discarded and the last persisted profile remains visible.

**AC-PROFILE-UPDATE-03: Logout always available**  
- **Given** the profile view (editing or read-only)  
- **When** the user taps **Log Out**  
- **Then** the session ends per AC-AUTH-07.

---

### IV. Team Creation and Management (My Teams)

**Story**  
As a team leader, I want to create teams, invite members by username, and curate the roster so that only the right people participate in polls.

**Acceptance Criteria**

**AC-TEAM-01: Create team from dialog**  
- **Given** the **My Teams** screen  
- **When** the user taps **Create new team**, enters a non-empty team name, and confirms  
- **Then** a Firestore document is created with the user as leader and sole member,  
- **And** the RecyclerView immediately shows the new card.

**AC-TEAM-02: Validation for empty team name**  
- **Given** the Create Team dialog  
- **When** the name field is blank  
- **Then** tapping **Create** immediately short-circuits the handler, shows the toast “Please enter a team name”,  
- **And** no Firestore write is attempted.

**AC-TEAM-03: Team details overview**  
- **Given** a team card is tapped  
- **When** **Team Detail** opens  
- **Then** it shows member count, last poll label, and an **Active** / **Inactive** indicator tied to `currentlyOpenPoll`.

**AC-TEAM-04: Add member by username**  
- **Given** the leader is on **Team Detail**  
- **When** they type a registered username (case-insensitive, shown as `@username`) and tap **+**  
- **Then** the backend lookup succeeds, `members` array gains that UID,  
- **And** the Compose list refreshes with badges (Leader / You).

**AC-TEAM-05: Add member validation**  
- **Given** the add-member field  
- **When** an unknown or already-in-team username is entered  
- **Then** the app shows “User not found” or “User already in team”, respectively, without mutating Firestore.

**AC-TEAM-06: Remove member (leader only)**  
- **Given** the leader is viewing the member list  
- **When** they tap the trash icon on a non-leader member and confirm the dialog  
- **Then** that UID is removed from `members`, and the row disappears.

**AC-TEAM-07: Leave team (non-leader)**  
- **Given** a non-leader is on **Team Detail**  
- **When** they tap **Leave Team** and confirm  
- **Then** their UID is removed from the team and the card vanishes from **My Teams**.

**AC-TEAM-08: Permissions enforced**  
- **Given** a user who is not the leader  
- **When** they view **Team Detail**  
- **Then** the add/remove controls are hidden or disabled, ensuring only leaders can change membership.

---

### V. Soft Preference Tuning (My Preferences)

**Story**  
As a user, I want to adjust my current favorite cuisines and spice tolerance without touching my hard constraints so that future rankings reflect my mood.

**Acceptance Criteria**

**AC-PREF-01: Edit mode toggle**  
- **Given** the **My Preferences** screen  
- **When** the user taps **Edit Preferences**  
- **Then** the multi-select cuisine chips and spice slider become interactive, with an app bar showing Cancel/Save actions.

**AC-PREF-02: Persist soft preferences**  
- **Given** the user selected new cuisines and/or a new spice level while editing  
- **When** they tap the check icon  
- **Then** the ViewModel saves the soft preference payload via `UserProfileRepository`, shows a snackbar “Preferences saved”,  
- **And** the controls revert to read-only mode.

**AC-PREF-03: Cancel editing**  
- **Given** edits are in progress  
- **When** the user taps the close icon  
- **Then** unsaved selections are discarded and the previous values remain.

---

### VI. Team Vote Session & Recommendations

**Story**  
As a team, we want to run structured meal polls so that everyone can veto unwanted menus, vote, and see the finalized recommendation.

**Acceptance Criteria**

**AC-POLL-01: Start poll (leader only, fixed timers)**  
- **Given** the user is the team leader and no poll is active  
- **When** they tap **Start New Poll**, enter a poll non-empty title, optionally fill Poll Details, and keep at least one member selected  
- **Then** the backend creates the session with Phase 1 = 3:00 and Phase 2 = 1:00 (server-authoritative), returns 'pollId', and the app navigates to the voting session.

**AC-POLL-02: Poll setup validation**  
- **Given** the poll setup screen  
- **When** the title is blank or no members are selected  
- **Then** tapping **Start New Poll** returns early, surfaces the toast (“Poll Title cannot be empty.” / “Select at least one member.”),  
- **And** no API call is made until both fields are valid.

**AC-POLL-03: Join active poll**  
- **Given** a team has an active poll 
- **When** any selected participant taps **Join Active Poll**
- **Then** the session loads with the correct phase UI and server timers.

**AC-POLL-04: Phase 1 multi-choice voting with veto**  
- **Given** Phase 1 is active  
- **When** a member selects items and optionally vetoes one candidate
- **Then** the veto removes that item and replaces it with the next-best; any participant who had that item ID selected is auto-deselected, set to Needs Review, and prompted to re-lock; others remain locked.

**AC-POLL-05: Phase 2 single-choice voting**  
- **Given** Phase 2 is active  
- **When** a member selects exactly one candidate and taps **Lock In Vote**
- **Then** the vote is submitted, the member is marked Locked, and further edits are blocked.

**AC-POLL-06: Results & completion**  
- **Given** the poll closes and the **Results** screen is shown  
- **When** the user taps **Return to My Teams.**
- **Then** the app finalizes the poll on the backend (status=completed, winner persisted, active flag cleared) idempotently and navigates to My Teams, where the team shows Active Poll = off and Last Meal Poll updated.

---

# 6. Non-functional Requirements:
| Non-functional requirement | Details |
|---|---|
| Performance | The system should return a Top-5 recommendation and render poll UIs quickly, with typical group decisions completed within about 2 minutes for teams of up to five members. |
| Reliability & availability | Poll creation, voting, and notifications should be idempotent and resilient to retries. |
| Usability & accessibility | Interactions should be one-tap where possible with clear “why” explanations, readable text, and accessible labels and touch targets that meet common mobile accessibility guidelines. |
| Design consistency | Screens should follow consistent patterns for polling and explanations, use a shared component library, and avoid visual drift across views and releases. |


# 7. User Interface Requirements
## 7.1 Views


### User Auth
---
![userauth](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-05/main/docs/auth.png)

### Startup
---
![start](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-05/main/docs/startup.png)

### Team Creation
---
![teamc](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-05/main/docs/teamcreate.png)

### Team Management
---
![myteamteam](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-05/main/docs/myteamteam.png)

### My Profile Page
---
![myprofprof](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-05/main/docs/myprofprof.png)

### My Preferences Page
---
![myprefpref](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-05/main/docs/myprefpref.png)

### Voting Session
---
![voting](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-05/main/docs/voting.png)