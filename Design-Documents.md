
  ##  Document Revision History
  | Version | Date | Author(s) | Key Updates |
  |----------|------|------------|--------------|
  | 1.6 | Nov 30 2025 | 하동완 | Added: Two-Phase Voting System, Veto Feature, Backend API Reference, AI
  Recommendation Details, Real-Time Sync, Deployment Configuration |
  | 1.5 | Nov 30 2025 | 쉬슈잔 | Update Testing Plan & Unit Testing Result |
  | 1.4 | Nov 16 2025 | 안종혁 | Update DB Schema |
  | 1.3 | Nov 02 2025 | 쉬슈잔 | Update system architecture, Testing Plan |
  | 1.2 | Oct 26 2025 | 쉬슈잔 | Update system architecture, class diagrams |
  | 1.1 | Oct 5 2025 | 장세희 | Added system architecture, class diagrams, database model, testing plan |
  | 1.0 | Oct 1 2025 | 강시온 | Initial version: Added template |

  ---

  ## System Design

  ### **1. High-Level Architecture**

  Our application follows the **Client–Server Architecture** with a clear separation between **Frontend**, **Backend**,
   **Firebase**, and **AI Recommendation Layer**.

  The **Frontend (Android)** communicates with the **Flask REST API** hosted on **Render**
  (`https://veato-1.onrender.com/`) via **Retrofit (HTTP/JSON)** with optimized timeouts (60s connect, 90s read, 60s
  write) to handle Render cold starts and LLM processing. The **Backend** handles authentication, retrieves and stores
  user and team data in **Firebase Firestore**, and manages **real-time poll synchronization** through 1-second polling
   intervals.

  When a team starts a meal poll, the **Backend** calls the **AI Recommendation Layer**, which filters a **290-item 
  food database** by team constraints (dietary restrictions, allergies, preferences) and ranks results using **OpenAI's
   LLM**. The backend returns **15 personalized menu recommendations** to the Android app.

  The app implements a **Two-Phase Voting System**:
  - **Phase 1**: Approval voting where users select multiple acceptable options and can veto one candidate
  - **Phase 2**: Ranked choice voting among the Top 3 candidates from Phase 1

  ![High Level System Architecture](https://github.com/user-attachments/assets/1bcba583-9302-4bc8-9a28-6d1e87fbb17b)

  ***

  #### **External Libraries**
  - **Frontend (Android)**
    - Kotlin
    - Retrofit (REST API communication with 60s/90s/60s timeouts)
    - Firebase Auth & Firestore SDK (Data Management)
    - Jetpack Compose (Declarative UI)
    - Coroutines (Async operations and real-time polling)
    
  - **Backend (Flask on Render)**
    - Flask REST API (hosted at https://veato-1.onrender.com/)
    - Firebase Admin SDK 
    - OpenAI API (GPT-4o-mini for food ranking)
    - Requests / HTTPX (LLM API calls)
    
  - **AI Recommendation Module**
    - Food Database (290 dishes with nutrition data)
    - OpenAI GPT-4o-mini (Prompt-based ranking engine)
    - Database-first filtering + LLM ranking approach

  ---

  ## Two-Phase Voting System

  Our application implements a sophisticated two-phase voting mechanism to ensure fair and democratic meal selection:

  ### Phase 1: Approval Voting with Veto

  **Duration:** Configurable (default: 1-5 minutes)

  **User Actions:**
  - **Approve Multiple Candidates**: Users can select multiple menu options they find acceptable
  - **Veto One Candidate** (Optional): Each user can reject exactly one option they strongly dislike
    - Vetoed candidate is **immediately replaced** with a new recommendation from the backend
    - Veto power can only be used **once** per poll
    - Replacement candidate appears at the bottom of the list

  **Voting Mechanics:**
  - Approval votes are tallied as +1 for each user
  - Veto counts as -1 for the rejected candidate
  - **Net score = Approvals - Rejections**

  **Lock-In System:**
  - Users can modify their votes until they click **"Lock In Vote"**
  - Once locked in, votes cannot be changed
  - Real-time counter shows how many team members have locked in
  - Poll automatically transitions to Phase 2 when:
    - **All members have locked in their votes**, OR
    - **Timer expires** (with at least one vote submitted)

  **Phase 1 → Phase 2 Transition Logic:**
  ```python
  if all_users_voted:
      transition_to_phase2()
  elif timer_expired and at_least_one_vote:
      transition_to_phase2()
  elif timer_expired and no_votes:
      close_poll_with_no_winner()

  Phase 2: Ranked Choice Voting

  Duration: Same as Phase 1 duration

  Candidate Selection:
  - Top 3 candidates from Phase 1 advance to Phase 2
  - Ranking criteria:
    a. Primary: Net approval score (approvals - rejections)
    b. Tiebreaker: Original LLM ranking from recommendation engine

  User Actions:
  - Select exactly ONE favorite from the Top 3
  - Cannot approve multiple options
  - Lock-in mechanism works the same as Phase 1

  Winner Determination:
  - Candidate with most votes wins
  - In case of tie: Original LLM ranking is used as tiebreaker
  - Results are displayed immediately after poll closes

  Phase 2 Closure:
  - Closes when all members vote OR timer expires
  - 30-second grace period if some members haven't voted
  - After grace period, poll closes with existing votes

  State Reset Between Phases

  When transitioning from Phase 1 to Phase 2, the system automatically resets:
  - voted status → false for all users
  - Selected indices → cleared
  - Lock-in status → reset
  - Phase 1 approval counts → preserved for display in Phase 2

  This allows users to vote immediately in Phase 2 without leaving the poll screen.

  Visual Indicators

  Phase 1:
  - Header: "Phase 1: Approval Voting"
  - Color scheme: Blue/Primary theme
  - Vote count display: "X votes" below each candidate
  - Veto button: Red "X" icon on each candidate card

  Phase 2:
  - Header: "Phase 2: Final Vote"
  - Color scheme: Red/Accent theme
  - Vote count display: "X votes in Phase 1" (read-only reference)
  - Single-selection radio buttons

  ---
  Veto/Rejection Feature (Phase 1)

  Overview

  Each team member can reject (veto) exactly one candidate during Phase 1 voting. This feature ensures that strongly
  disliked options are removed from consideration.

  User Flow

  1. Initial State: All candidates have a red "X" button
  2. Click X: Confirmation dialog appears
  "Are you sure you want to reject [Candidate Name]?"
  "This will permanently remove it from your options."
  [Cancel] [Reject]
  3. Confirm Rejection:
    - Loading spinner appears
    - API call to backend (POST /polls/{pollId}/reject-candidate)
    - Rejected candidate is replaced with new recommendation
  4. Post-Rejection:
    - Only the rejected candidate shows enabled "X" button (to undo)
    - All other candidates have disabled "X" buttons
    - Rejected candidate displays with strikethrough styling

  Backend Implementation

  Endpoint: POST /polls/{pollId}/reject-candidate

  Request:
  {
    "candidateIndex": 2
  }

  Response: Returns updated poll object with replacement candidate

  Backend Logic:
  def reject_candidate_immediately(poll_id, candidate_index):
      # 1. Mark candidate as rejected in user's vote
      # 2. Get replacement from remaining candidates (by LLM ranking)
      # 3. Update visibleCandidates list
      # 4. Return updated poll with replacement

  Frontend State Management

  PollViewModel.kt tracks rejection state by candidate name (not index):

  data class PollScreenState(
      val rejectionUsed: Boolean = false,
      val rejectedCandidateName: String? = null,  // Stores NAME for stability
      val isVetoing: Boolean = false,             // Loading state
      val vetoError: String? = null               // Error handling
  )

  Why track by name?
  - Candidate indices change when list is updated
  - Candidate names are stable identifiers
  - Allows UI to correctly highlight rejected item after replacement

  Error Handling

  Network Failure:
  - Error message: "Failed to reject menu. Please try again."
  - Rejection is NOT applied locally
  - User can retry the veto

  Already Rejected:
  - Backend validates user hasn't already rejected a candidate
  - Returns 400 error if attempting to reject a second candidate

  ---
  Backend API Reference

  Base URL (Production): https://veato-1.onrender.com/

  Authentication: All requests must include X-User-Id header with Firebase UID

  Timeout Configuration:
  - Connect Timeout: 60 seconds
  - Read Timeout: 90 seconds (to handle Render cold starts + LLM processing)
  - Write Timeout: 60 seconds

  ---
  Start New Poll

  Endpoint: POST /polls/start

  Request Body:
  {
    "teamId": "team123",
    "pollTitle": "Lunch Decision",
    "durationMinutes": 3,
    "includedMemberIds": ["user1", "user2", "user3"],
    "occasionNote": "recommend Korean food high protein"
  }

  Response (200 OK):
  {
    "pollId": "abc123xyz",
    "teamId": "team123",
    "message": "Poll started successfully"
  }

  Error Responses:
  - 400: Invalid request (missing fields, invalid duration)
  - 404: Team not found
  - 500: Internal server error (LLM failure, database error)

  ---
  Get Poll State

  Endpoint: GET /polls/{pollId}

  Headers:
  - X-User-Id: Current user's Firebase UID

  Response (Phase 1 - 200 OK):
  {
    "pollId": "abc123",
    "pollTitle": "Lunch Decision",
    "teamId": "team123",
    "teamName": "Engineering Team",
    "phase": "phase1",
    "status": "active",
    "startedTime": "2025-11-30T10:00:00Z",
    "duration": 3,
    "remainingSeconds": 145,
    "candidates": [
      {"name": "Bibimbap", "ranking": 1},
      {"name": "Kimchi Jjigae", "ranking": 2}
    ],
    "yourApprovedCandidates": ["Bibimbap"],
    "yourRejectedCandidate": null,
    "hasCurrentUserLockedIn": false,
    "lockedInUserCount": 1,
    "totalMemberCount": 3
  }

  Response (Phase 2 - 200 OK):
  {
    "pollId": "abc123",
    "phase": "phase2",
    "status": "active",
    "candidates": [
      {"name": "Bibimbap", "phase1ApprovalCount": 3},
      {"name": "Kimchi Jjigae", "phase1ApprovalCount": 2},
      {"name": "Bulgogi", "phase1ApprovalCount": 2}
    ],
    "yourSelectedCandidate": "Bibimbap",
    "hasCurrentUserLockedIn": false,
    "lockedInUserCount": 0,
    "totalMemberCount": 3
  }

  Response (Closed - 200 OK):
  {
    "pollId": "abc123",
    "phase": "closed",
    "status": "closed",
    "results": [
      {"name": "Bibimbap", "voteCount": 2},
      {"name": "Kimchi Jjigae", "voteCount": 1}
    ],
    "winner": "Bibimbap"
  }

  ---
  Submit Phase 1 Vote

  Endpoint: POST /polls/{pollId}/phase1-vote

  Request Body:
  {
    "approved": [0, 1, 3],
    "rejected": 2
  }

  Response (200 OK):
  {
    "message": "Vote submitted successfully"
  }

  ---
  Submit Phase 2 Vote

  Endpoint: POST /polls/{pollId}/phase2-vote

  Request Body:
  {
    "selectedIndex": 0
  }

  Response (200 OK):
  {
    "message": "Vote submitted successfully"
  }

  ---
  Reject Candidate

  Endpoint: POST /polls/{pollId}/reject-candidate

  Request Body:
  {
    "candidateIndex": 2
  }

  Response (200 OK): Returns updated poll object with replacement candidate

  ---
  AI-Powered Recommendation Engine

  Architecture Overview

  Database-First Approach:
  1. Filter 290-item food database by hard constraints
  2. Rank filtered results using LLM with soft preferences
  3. Return top 15 candidates optimized for the group

  Food Database

  Total Items: 290 dishes across 6 cuisines

  Data Schema (per dish):
  {
    "name": "Bibimbap",
    "cuisine": "korean",
    "spice_level": 3,
    "is_vegetarian": false,
    "allergens": ["sesame", "soy"],
    "disliked_ingredients": [],
    "protein_g": 15,
    "fat_g": 8,
    "carbs_g": 45,
    "calories": 450
  }

  Cuisine Distribution:
  - Korean: 85 dishes
  - Western: 73 dishes
  - Japanese: 39 dishes
  - Chinese: 37 dishes
  - Southeast Asian: 33 dishes
  - Indian: 23 dishes

  Recommendation Flow

  Step 1: Build Group Constraints

  Hard Constraints (MUST satisfy for all members):
  - Dietary restrictions (vegetarian, vegan, etc.)
  - Allergens (nuts, shellfish, dairy, etc.)
  - Disliked ingredients (mushrooms, eggplant, etc.)

  Soft Preferences (for ranking):
  - Favorite cuisines
  - Spice tolerances (minimum across group)
  - Nutrition preferences (from occasion note)

  Step 2: Database Filtering

  compatible_foods = []
  for food in food_database:
      if violates_dietary_restrictions(food):
          continue
      if contains_allergens(food):
          continue
      if contains_disliked_ingredients(food):
          continue
      compatible_foods.append(food)

  Typical Result: 150-250 foods remain after filtering

  Step 3: Nutrition Filtering (if applicable)

  Occasion notes are parsed for nutrition keywords:
  - "high protein" → Sort by protein_g (descending)
  - "low fat" → Sort by fat_g (ascending)
  - "low carb" → Sort by carbs_g (ascending)
  - "low calorie" → Sort by calories (ascending)

  Step 4: LLM Ranking

  Model: GPT-4o-mini

  Prompt Template:
  You are a food recommendation expert. Rank these foods based on how well they match the group's preferences.

  GROUP PREFERENCES:
  - Favorite cuisines: korean, japanese
  - Spice tolerance: MEDIUM (1-3 on scale of 0-5)
  - Occasion: "Team lunch after project completion"

  FOODS TO RANK:
  1. Bibimbap (korean, spice 3/5, protein 15g)
  2. Kimchi Jjigae (korean, spice 4/5, protein 12g)
  ...

  Return the top 15 foods ranked by best fit, as a JSON array.

  Step 5: Return Top 15

  Final 15 candidates include:
  - Original LLM ranking (1-15) for tie-breaking
  - Full dish metadata for display

  Performance

  Typical Latency:
  - Cold start (Render): 30-40 seconds
  - Warm request: 3-5 seconds

  ---
  Real-Time Poll Synchronization

  Polling Mechanism

  Client-Side (PollViewModel.kt):

  fun observePoll() {
      while (poll.isOpen) {
          val updatedPoll = repository.getPoll(pollId)

          // Check for phase changes
          if (currentPhase != updatedPoll.phase) {
              resetVotingState()  // Allow voting in new phase
          }

          updateState(updatedPoll)
          delay(1000)  // Poll every 1 second
      }
  }

  Update Frequency:
  - Active polls: Every 1 second
  - Closed polls: Polling stops

  Synchronization Events

  Phase Transition:
  1. Backend transitions poll when conditions met
  2. Next client poll detects phase: "phase2"
  3. ViewModel resets: voted = false, selectedIndices = emptySet()
  4. UI switches to Phase 2 screen automatically
  5. Users can vote immediately without refresh

  Lock-In Updates:
  - lockedInUserCount updates every second
  - Progress indicator: "2/3 members locked in"

  Veto/Rejection:
  - Replacement appears within 1 second for all users
  - Candidate list updates smoothly

  Network Resilience

  try {
      poll = repository.getPoll(pollId)
      delay(1000)
  } catch (e: Exception) {
      delay(3000)  // Longer delay on error
  }

  ---
  Deployment Configuration

  Production Environment

  Backend:
  - Platform: Render.com (Free Tier)
  - URL: https://veato-1.onrender.com/
  - Runtime: Python 3.11
  - Framework: Flask 3.0

  Frontend:
  - Platform: Android APK
  - Min SDK: API 24 (Android 7.0)
  - Target SDK: API 34 (Android 14)

  Database:
  - Platform: Firebase Firestore
  - Region: asia-northeast3 (Seoul)

  Authentication:
  - Platform: Firebase Auth
  - Methods: Google Sign-In, Email/Password

  Environment Variables

  Backend (.env):
  GOOGLE_APPLICATION_CREDENTIALS=./firebase-credentials.json
  OPENAI_API_KEY=sk-...
  FLASK_ENV=production
  PORT=5001

  Android (RetrofitClient.kt):
  private const val BASE_URL = "https://veato-1.onrender.com/"

  .connectTimeout(60, TimeUnit.SECONDS)
  .readTimeout(90, TimeUnit.SECONDS)
  .writeTimeout(60, TimeUnit.SECONDS)

  Firebase Security Rules

  rules_version = '2';
  service cloud.firestore {
    match /databases/{database}/documents {
      match /users/{userId} {
        allow read: if request.auth != null;
        allow write: if request.auth.uid == userId;
      }

      match /usernames/{username} {
        allow read: if request.auth != null;
        allow create: if request.auth != null;
        allow delete: if request.auth.uid == resource.data.uid;
      }

      match /teams/{teamId} {
        allow read: if request.auth.uid in resource.data.members;
        allow create: if request.auth != null;
        allow update: if request.auth.uid in resource.data.members;
        allow delete: if request.auth.uid == resource.data.leaderId;
      }

      match /polls/{pollId} {
        allow read: if request.auth != null;
      }
    }
  }

  ---
  Class Diagrams and Data Models

  1. User Authentication & Onboarding Module

  Handles user registration, login, onboarding status checking, and session management through Firebase Authentication
  and Firestore.

  Key Classes

  - LoginActivity, RegisterActivity, MainActivity, OnboardingActivity
  - User, UsernameIndex

  Responsibilities
  - LoginActivity: Handles user authentication, password reset, and navigation
  - RegisterActivity: Manages new account creation
  - OnboardingActivity: Guides first-time users through setup
  - MainActivity: Displays main interface after authentication
  - User: Represents user profile data
  - UsernameIndex: Maps usernames to UIDs for username-based member search

  ---
  2. User Profile & Onboarding Flow

  Manages user preferences (dietary, budget, cuisine, etc.).

  | https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-05/main/docs/Picture2.png |
  https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-05/main/docs/Picture3.png |
  https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-05/main/docs/Picture4.png |
  |--------------------------------------------------------------------------------------------------|-----------------
  ---------------------------------------------------------------------------------|-----------------------------------
  ---------------------------------------------------------------|

  Key Components

  - OnboardingViewModel, OnboardingState, OnboardingScreen
  - UserProfileRepository, UserProfileRepositoryImpl
  - ProfileLocalDataSource, ProfileRemoteDataSource
  - UserProfile, HardConstraints, SoftPreferences

  ---
  3. Team & Voting Module

  Supports team creation, two-phase voting, and collaborative decision-making.

  | https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-05/main/docs/Picture5.png |
  https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-05/main/docs/Picture6.png |
  |--------------------------------------------------------------------------------------------------|-----------------
  ---------------------------------------------------------------------------------|

  Key Classes

  - TeamListActivity, TeamDetailActivity
  - VotingSessionActivity, VotingSessionViewModel
  - Phase1VoteScreen, Phase2VoteScreen, ResultsScreen
  - PollViewModel (manages two-phase voting state, veto, real-time sync)
  - Team, Poll, Candidate

  Responsibilities
  - VotingSessionActivity: Coordinates two-phase voting flow
  - PollViewModel: Manages poll state, phase transitions, 1-second polling
  - Phase1VoteScreen: Displays approval voting + veto UI
  - Phase2VoteScreen: Shows Top 3 for final selection

  ---
  Database Model Schema

  users Collection

  | Field               | Type      | Description                            |
  |---------------------|-----------|----------------------------------------|
  | uid                 | string    | User ID (document ID)                  |
  | username            | string    | Unique username for team member search |
  | fullName            | string    | User's full name                       |
  | email               | string    | Email address                          |
  | createdAt           | Timestamp | Account creation time                  |
  | lastUpdated         | Timestamp | Last profile update                    |
  | onboardingCompleted | boolean   | Onboarding status                      |
  | allergies           | string[]  | List of allergies                      |
  | avoidIngredients    | string[]  | Ingredients to avoid                   |
  | dietaryRestrictions | string[]  | Dietary restrictions                   |
  | favoriteCuisines    | string[]  | Preferred cuisines                     |
  | mealTypePreferences | string[]  | Preferred meal types                   |
  | portionPreference   | string    | Portion size                           |
  | spiceTolerance      | string    | Spice tolerance level                  |

  usernames Collection

  | Field | Type   | Description                    |
  |-------|--------|--------------------------------|
  | uid   | string | User ID who owns this username |

  Note: Document ID is the lowercase username for case-insensitive search

  teams Collection

  | Field             | Type        | Description            |
  |-------------------|-------------|------------------------|
  | id                | string      | Team ID (document ID)  |
  | name              | string      | Team name              |
  | leaderId          | string      | Leader user ID         |
  | members           | string[]    | Member user IDs        |
  | createdAt         | Timestamp   | Creation time          |
  | currentlyOpenPoll | string/null | Currently open poll ID |
  | lastMealPoll      | string      | Last poll result       |
  | lastMenu          | string      | Last selected menu     |
  | occasionType      | string      | Type of occasion       |

  polls Collection

  | Field             | Type               | Description                                             |
  |-------------------|--------------------|---------------------------------------------------------|
  | teamId            | string             | Team ID                                                 |
  | teamName          | string             | Team name                                               |
  | pollTitle         | string             | Poll title                                              |
  | duration          | number             | Duration (minutes)                                      |
  | startedTime       | Timestamp          | Start time                                              |
  | status            | string             | "active" or "closed"                                    |
  | phase             | string             | "phase1", "phase2", or "closed"                         |
  | allCandidates     | object[]           | All candidates with metadata (name, ranking, nutrition) |
  | candidates        | string[]           | Current visible candidates                              |
  | visibleCandidates | string[]           | Candidates shown to users                               |
  | phase1Votes       | map<string,object> | User ID → {approved: string[], rejected: string}        |
  | phase2Candidates  | string[]           | Top 3 advancing to Phase 2                              |
  | phase2Votes       | map<string,string> | User ID → selected candidate                            |
  | lockedInUsers     | string[]           | Users who locked in votes                               |
  | resultRanking     | string[]           | Final ranking                                           |

  Example Phase 1 Vote:
  "phase1Votes": {
    "user123": {
      "approved": ["Bibimbap", "Kimchi Jjigae"],
      "rejected": "Bulgogi"
    }
  }

  Example Phase 2 Vote:
  "phase2Votes": {
    "user123": "Bibimbap"
  }

  ---
  Testing Plan

  1. Architecture & Testing Goal

  Our project follows MVVM architecture. Testing goal: ≥80% statement coverage across Model, ViewModel, and View
  layers.

  | Layer       | Responsibility                                   | Framework                | Coverage Goal |
  |-------------|--------------------------------------------------|--------------------------|---------------|
  | Model       | Business logic, Firestore operations             | JUnit 4, Mockito         | ≥80%          |
  | ViewModel   | UI state, two-phase voting logic, real-time sync | JUnit 4, Coroutines Test | ≥80%          |
  | View        | Compose UI, phase transitions, veto animations   | Robolectric, Espresso    | ≥75%          |
  | Integration | End-to-end auth → voting → results               | Espresso                 | ≥70%          |

  2. Test Coverage Strategy

  - Statement coverage (C₀): ≥80%
  - Branch coverage (C₁): ≥70% for ViewModel
  - Tools: JaCoCo for coverage reports
  - Test sources:
    - app/src/test/java → Unit tests
    - app/src/androidTest/java → Integration tests

  3. Test Execution Schedule

  | Phase       | When           | Scope                       |
  |-------------|----------------|-----------------------------|
  | Development | Every commit   | Local unit tests            |
  | PR Review   | Before merge   | Full suite + coverage       |
  | Pre-Release | Feature freeze | Full regression + manual QA |

  4. Tools & Frameworks

  - JUnit 4: Unit testing
  - Mockito + mockito-kotlin: Mocking
  - Kotlin Coroutines Test: Async testing
  - Robolectric: JVM-based Compose UI tests
  - Espresso: Integration & UI tests
  - Truth: Assertions
  - JaCoCo: Coverage reports

  5. Results

  a. Unit Testing

  - Location: app/src/test/java
  - Frameworks: JUnit 4, Mockito, Robolectric, Coroutines Test
  - Focus:
    - ViewModel state transitions (Phase 1 ↔ Phase 2)
    - Voting logic validation
    - Veto feature error handling
    - Real-time polling simulation

  b. Integration Testing

  - Location: app/src/androidTest/java
  - Frameworks: AndroidJUnit4, Espresso
  - Focus:
    - Two-phase voting end-to-end
    - Phase transition without page exit
    - Veto and replacement flow
    - Lock-in synchronization

  ---
  Test Suite Results

  | Class                              | Tests | Failures | Skipped | Duration | Success Rate |
  |------------------------------------|-------|----------|---------|----------|--------------|
  | PreferencesIntegrationTest         | 6     | 0        | 0       | 6s       | 100%         |
  | ProfileActivityIntegrationTest     | 16    | 0        | 0       | 13s      | 100%         |
  | TeamIntegrationTest                | 12    | 0        | 0       | 13s      | 100%         |
  | VoteSettingActivityIntegrationTest | 8     | 0        | 0       | 15s      | 100%         |

  Test Highlights

  PreferencesIntegrationTest (6/6 passed)
  - Navigation to MyTeams and MyProfile
  - Spice tolerance and cuisine options display
  - Preference saving and updates

  ProfileActivityIntegrationTest (16/16 passed)
  - Edit Mode validation
  - Dietary restriction chips
  - Bottom navigation consistency

  TeamIntegrationTest (12/12 passed)
  - Team creation dialog validation
  - Leader-only Start Poll button visibility
  - Team detail navigation

  VoteSettingActivityIntegrationTest (8/8 passed)
  - Poll creation validation
  - Empty title handling
  - Member selection logic
  - Duration dropdown functionality

  ---
  Acceptance Testing

  | #   | User Story                                 | Expected Result                 |
  |-----|--------------------------------------------|---------------------------------|
  | 1   | As a new user, I can register and log in   | Redirect to main screen         |
  | 2   | As a user, I can set preferences           | Profile saved to Firestore      |
  | 3   | As a user, I can create/join teams         | Team visible in dashboard       |
  | 4   | As a team, we start a two-phase vote       | Phase 1 → Phase 2 → Results     |
  | 5   | As a voter, I can veto one option          | Replacement appears immediately |
  | 6   | As a voter, I vote in Phase 2 without exit | Seamless transition             |