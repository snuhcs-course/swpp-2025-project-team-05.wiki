# 1. Document Revision History
* v1.2 (2025-10-14) Updated user story.
* v1.1 (2025-10-05) Linked images with project assets
* v1.0 (2025-10-02) Added user story.

# 2. Project Abstract
“Veato” is a group meal decision assistant that removes the friction of “what should we eat?” by separating hard constraints (allergies, dietary rules, budget caps) from soft preferences (cuisine, spice, heaviness, price sensitivity), filtering candidates by hard constraints first, and then ranking options with a weighted Borda + veto aggregation. The MVP focuses on menu/category (not venue) to maximize feasibility and minimize time-to-consensus for small groups (3–6). Core features include team creation/invites, Top-3 poll recommendations, one-tap voting with tie-breakers, meal logging with satisfaction check-ins, and explainability (“why was this suggested?”). 


# 3. Customer
Primary users are small groups (friends, classmates, clubs, teams, families) that frequently struggle to agree on a menu and need a fast, fair consensus.

# 4. Competitive Landscape
| Feature / App                                       | General Food Finders | Polling Tools | **Veato (This App)** |
| --------------------------------------------------- | -------------------- | ------------- | -------------------- |
| Constraint-first filtering (allergy/budget veto)    | Limited              | None          | **Yes**              |
| Soft-preference aggregation (weighted Borda + veto) | No                   | No            | **Yes**              |
| Team creation & invite link/code                    | Some                 | Yes           | **Yes**              |
| Top-3 auto-proposal for polls                       | No                   | No            | **Yes**              |
| Explainability (“why this?”)                        | Rare                 | No            | **Yes**              |
| Learning from logs (online updates)                 | Rare                 | No            | **Yes**              |
| Privacy controls (hide items, delete/export)        | Varies               | No            | **Yes**              |


# 5. Functional Requirements
## User Stories

### I. User Authentication

- Story:  
    As a new user, I want to create an account with an ID and password so that I can securely access and personalize my experience within the app.  

- Acceptance Criteria:  
	- Account credentials are stored securely.  
	- Users can log in and log out anytime.  
	- Users can register and login using Kakao/Google account  

---

### II. Smart Food Profile Setup (First Startup)

- Story:  
    As a user, I want to input my dietary restrictions, preferred cuisines, spice tolerance, budget, and meal timing/schedule when I first use the app so that the system can automatically generate menu recommendations that fit my lifestyle.  
    
- Acceptance Criteria:  
	- Hard constraints (e.g., allergies, vegetarianism, halal) are always enforced and never violated.
	- Soft constraints influence menu ranking but do not override hard constraints.
	- Profile setup is divided into two parts:
		1. Hard Constraints Setup: A straightforward step where users specify non-negotiable restrictions (e.g., allergies, diets).
		    
		2. Soft Constraints Setup:
			- Users select preferred food categories (e.g., meat, fish, fast food, salads, etc.).
			- From the selected categories, the system randomly presents ~10 menu items.
			- Users rate each item as good, so-so, or bad, which initializes their preference profile.  

---

### III. Updating Food Profiles

- Story:  
    As a user, I want to view, update, or delete my food profile so that my changing preferences and restrictions are always reflected in group recommendations.  

- Acceptance Criteria:  
	- Users can update constraints or preferences at any time.  
	- Updates are immediately applied in the next recommendation session.  

---

### IV. Voting Session & Team Recommendation

- Story:  
    As a team leader, I want to create a team (via invitation links) and start a voting session so that members can collaboratively vote on menus that satisfy everyone’s profiles and constraints.  

- Acceptance Criteria:  
	- Team Setup
		- Leader can set a team name and an optional password.  
		- Invitation link allows members to join.
	- Voting Session Flow
		- Candidate Generation
			- Server proposes 5 items using each member’s profile
		- Veto Round (anonymous, 1 per user)
			- Each user may veto exactly one item.
			- If an item receives ≥1 veto, it is swapped out with the best next candidate.
		- Locking the Final 5
			- The 5 candidates are locked once either all members press “OK with this 5”, or a timer T expires (e.g, 15 seconds).
		- Final Ranking Vote
			- Each user selects their Top 2 items and server aggregates votes into a ranked list of the 5.
		- Outcome & Logging
			- Ranked list is displayed to all members.
			- Leader selects the actual eaten item.
			- Outcome is logged to update both team and individual preference models. 
 
---

### V. Menu Logging

- Story:  
    As a user, I want to log my meals by searching for food and selecting its category/details so that I can keep a record of my eating habits without tedious manual input.  

- Acceptance Criteria:  
	- Search query matches to known food categories (e.g., “치즈김밥” → “김밥”).  
	- Users can add rating, notable ingredients or skip detailed entry.  
	- Desserts and drinks are excluded from logging suggestions.

---

### VI. Secure Data Storage

- Story:  
    As a user, I want my account and profile data to be stored securely so that I can trust that my personal information is safe.  

- Acceptance Criteria:  
	Data is encrypted in storage and transit.  

---

### VII. Team Management

- Story:  
  As a user, I want to view and manage the teams I belong to—switching between them when making meal decisions, and leaving teams I no longer participate in—so that my team list stays relevant and I only receive necessary notifications.

- Acceptance Criteria:  
  - **Team List**  
    - “Team List” page shows all teams the user belongs to.  
    - Most recently active team appears at the top.  
    - Selecting a team displays its member list and recent sessions.  
  - **Leaving a Team**  
    - After leaving, the team no longer appears in the user’s list.  
    - The user stops receiving notifications from that team.  
    - The user no longer appears in that team’s member list.  
    - The user can rejoin later via a standard invitation link.

---

### VIII. Member Directory (Within Team)

- Story:  
  As a team member, I want to view the list of all members in my team so that I know who is included in the recommendation session.

- Acceptance Criteria:  
  - Member list updates in real time as members join or leave.  
  - Each member is identified by their username (and avatar if available).  

---

### IX. Session Participation Control

- Story:  
  As a team leader, I want to temporarily exclude members who are not joining today’s meal so that recommendations only reflect the actual participants.

- Acceptance Criteria:  
  - Before a session starts, the leader can toggle which members are included.  
  - Only included members receive session-related notifications.  
  - Excluded members do not affect candidate generation or voting.  

---

### X. Push Notifications (Future Feature)

- Story:  
  As a user, I want to receive push notifications when a recommendation session starts or when vote results are finalized so that I stay updated without opening the app.

- Acceptance Criteria:  
  - Notification is sent when a new session starts.  
  - Notification is sent when the final menu is chosen.  
  - Users can enable/disable these notifications in settings.  

---

### XI. Menu Explanations

- Story:  
  As a user, I want each recommended menu to include a short explanation (e.g., “matches 4/5 members’ preference”) so that I understand why it was suggested.

- Acceptance Criteria:  
  - Explanations highlight matching profile attributes (e.g., cuisine preference, spice level, budget).  
  - Explanations appear alongside each option during voting and in the session summary.  
  - Explanations never reveal sensitive individual data; only aggregated signals are shown.  

---

### XII. In-App Consensus View

- Story:  
  As a team member, I want to see the final recommended menu displayed in the app so that I can confirm the group’s decision at any time.

- Acceptance Criteria:  
  - The final chosen menu appears in the session summary page.  
  - All team members can view the final result and the ranked list.  
  - The outcome is stored for future reference and model updates.

# 6. Non-functional Requirements:
| Non-functional requirement | Details |
|---|---|
| Performance | The system should return a Top-3 recommendation and render poll UIs quickly, with typical group decisions completed within about 2 minutes for teams of up to five members. |
| Reliability & availability | Poll creation, voting, and notifications should be idempotent and resilient to retries. |
| Usability & accessibility | Interactions should be one-tap where possible with clear “why” explanations, readable text, and accessible labels and touch targets that meet common mobile accessibility guidelines. |
| Design consistency | Screens should follow consistent patterns for polling and explanations, use a shared component library, and avoid visual drift across views and releases. |


# 7. User Interface Requirements
## 7.1 Workflow 
![Workflow](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-05/main/docs/Workflow.png)

## 7.2 UI Wireframe
![UIwireframe](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-05/main/docs/UIwireframe.png)
