# Document Revision History
* v1 (2025-10-02) Added user story.

# Project Abstract
Deciding “what to eat next” is a universal micro‑pain for individuals but slow and awkward for groups. Solo decisions are easy; group decisions are slow and often awkward. We aim to remove friction with an AI‑assisted recommender that learns each person’s preferences and constraints, then proposes a small set of menus that maximize group satisfaction while respecting hard constraints (e.g., allergies) through constraint-first, group-level decision optimization.


# Customer

# Competitive Landscape

# Functional Requirements
## User Stories

### 1. User Authentication

- Story:  
    As a new user, I want to create an account with an ID and password so that I can securely access and personalize my experience within the app.  

- Acceptance Criteria:  
	- Account credentials are stored securely.  
	- Users can log in and log out anytime.  
	- Users can register and login using Kakao/Google account  

---

### 2. Smart Food Profile Setup (First Startup)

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

### 3. Updating Food Profiles

- Story:  
    As a user, I want to view, update, or delete my food profile so that my changing preferences and restrictions are always reflected in group recommendations.  

- Acceptance Criteria:  
	- Users can update constraints or preferences at any time.  
	- Updates are immediately applied in the next recommendation session.  

---

### 4. Voting Session & Team Recommendation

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

### 5. Menu Logging

- Story:  
    As a user, I want to log my meals by searching for food and selecting its category/details so that I can keep a record of my eating habits without tedious manual input.  

- Acceptance Criteria:  
	- Search query matches to known food categories (e.g., “치즈김밥” → “김밥”).  
	- Users can add rating, notable ingredients or skip detailed entry.  
	- Desserts and drinks are excluded from logging suggestions.

---

### 6. Secure Data Storage

- Story:  
    As a user, I want my account and profile data to be stored securely so that I can trust that my personal information is safe.  

- Acceptance Criteria:  
	Data is encrypted in storage and transit.  





# Non-functional Requirements:

# User Interface Requirements

