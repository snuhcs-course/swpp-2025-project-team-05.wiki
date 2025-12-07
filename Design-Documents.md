##  Document Revision History
| Version | Date | Author(s) | Key Updates |
|----------|------|------------|--------------|
| 1.6 | Dec 07 2025 | 쉬슈잔 | Initial version: Updated Whole Document |
| 1.5 | Nov 30 2025 | 쉬슈잔 | Initial version: Updated Testing Plan & Testing Result |
| 1.4 | Nov 16 2025 | 안종혁 | Initial version: Updated DB Schema |
| 1.3 | Nov 02 2025 | 쉬슈잔 | Initial version: Updated system architecture, Testing Plan |
| 1.2 | Oct 26 2025 | 쉬슈잔 | Initial version: Updated system architecture, class diagrams |
| 1.1 | Oct 5 2025 | 장세희 | Initial version: Added system architecture, class diagrams, database model, testing plan |
| 1.0 | Oct 1 2025 | 강시온 | Initial version: Added template |

---

## System Design

### **1. High-Level Architecture**

Our application adopts a **Client–Server Architecture** with four major components: **Frontend**, **Backend**, **Firebase**, and **AI Recommendation Layer**.  

The **Frontend (Android)** communicates with the **Flask REST API** hosted on **Render** via **Retrofit (HTTP/JSON)**. The **Backend** handles token-based authentication, retrieves and stores user and team data in **Firebase Firestore**, and is responsible for **real-time poll synchronization** across all members' devices.

When a team starts a meal poll, the **Backend** calls the **AI Recommendation Layer**, which consists of a **Food Database** and a **Prompt-based LLM (OpenAI)**. The LLM receives team constraints (dietary restrictions, allergies, preferences) and generates ranked menu recommendations. 
The backend then returns the **Top 5 menus** to the Android client. The frontend then allows users to view, vote, or veto, while listening to Firestore SnapshotListeners for real-time updates such as phase transitions, vote counts, veto actions, and updated candidate menus.
![High Level System Architecture](https://github.com/user-attachments/assets/c58a3fd3-5711-44f1-a517-4bb67f841c6c)


***

#### **External Libraries**
- **Frontend (Android)**
  - Kotlin
  - Retrofit (For REST API communication between frontend and backend)
  - Firebase Auth & Firestore SDK (For authentication & data management)
- **Backend (Flask on Render)**
  - Flask REST API (Hosted on Render) 
  - Firebase Admin SDK 
  - Requests / HTTPX (For making LLM API calls)
  - Pydantic / JSON Libraries (For structured data validation and response formatting)
- **AI Recommendation Module**
  - Food Database 
  - OpenAI Prompt-based LLM (Generates ranked food recommendations based on team constraints)
- **Firebase**
  - Firebase Firestore (Poll candidates, phases, votes, veto updates, ranked menus)
  - Firebase Authentication (Login & token validation)
  - Firebase Storage (For media storage)
---

## Class Diagrams and Data Models

### **1. User Authentication & Onboarding Module**
Handles user registration, login, onboarding status checking, and session management through Firebase Authentication and Firestore.

<img src="https://github.com/user-attachments/assets/9b0bb777-db9c-428b-b934-3d8e3c39b279" width="400" height="400">

#### **Key Classes**
- `LoginActivity`, `RegisterActivity`, `MainActivity`, `OnboardingActivity`
- `User`, `UsernameIndex`

**Responsibilities**
- `LoginActivity`: Handles user authentication, password reset, and navigation to registration, onboarding, or main screens based on Firestore user status.
- `RegisterActivity`: Manages new account creation and stores user data in Firestore.
- `OnboardingActivity`: Guides first-time users through setup and updates `onboardingCompleted` status.
- `MainActivity`: Displays the main interface after login or onboarding; manages logout flow.
- `User`: Represents user profile data in Firestore, including onboarding status.
- `UsernameIndex`: Maps each username to a unique uid for identification.

---

### **2. User Profile & Onboarding Flow**
Responsible for collecting and managing user preferences (dietary, budget, cuisine, etc.).

![Onboarding UML](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-05/main/docs/Picture2.png) | ![UserProfile Repository UML](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-05/main/docs/Picture3.png) | ![UserProfile Model UML](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-05/main/docs/Picture4.png)
|---|---|---|

#### **Key Components**
- `OnboardingViewModel`, `OnboardingState`, `OnboardingScreen`
- `UserProfileRepository`, `UserProfileRepositoryImpl`
- `ProfileLocalDataSource`, `ProfileRemoteDataSource`
- `UserProfile`, `HardConstraints`, `SoftPreferences`

**Responsibilities**
- `OnboardingViewModel`: Manages state and logic for onboarding screens.
- `UserProfileRepository`: Abstract interface to sync profile data.
- `ProfileLocalDataSource`: Local (Room/DataStore) persistence.
- `ProfileRemoteDataSource`: Remote (API) sync with backend.
- `UserProfile`: Core data class containing both hard and soft preferences.

---

### **3. Team & Menu Recommendation Module**
Supports team creation, history tracking, and collaborative menu voting.

| ![Team UML](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-05/main/docs/Picture5.png) | ![Voting Session UML](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-05/main/docs/Picture6.png) |
|---|---|

#### **Key Classes**
- `TeamListActivity`, `TeamDetailActivity`
- `Team`, `User`, `TeamMenuHistory`
- `VotingSessionActivity`, `VotingSessionViewModel`, `VoteRepository`
- `Ballot`, `Candidate`, `VoteResult`, `VoteRules`

**Responsibilities**
- `TeamListActivity`: Displays all teams for a user.
- `TeamDetailActivity`: Manages specific team details and session start.
- `Team`: Represents a group of users and their menu history.
- `VotingSessionActivity`: Handles voting sessions and result visualization.
- `VoteRepository`: Business logic layer managing session lifecycle and ballots.

---

## Firestore Schema

### `users` Collection — Schema

| Field                 | Type              | Description |
|-----------------------|-------------------|-------------|
| `uid`                 | string            | Unique user ID (Auth UID) |
| `username`            | string            | User’s chosen display name |
| `fullName`            | string            | User’s full name |
| `email`               | string            | Email address |
| `profileImageUrl`     | string            | Profile image |
| `createdAt`           | Timestamp         | Account creation time |
| `lastUpdated`         | Timestamp         | Last profile update time |
| `onboardingCompleted` | boolean           | Whether onboarding is completed |
| `allergies`           | string[]          | List of allergies |
| `avoidIngredients`    | string[]          | Ingredients to avoids |
| `dietaryRestrictions` | string[]          | Dietary restrictions |
| `favoriteCuisines`    | string[]          | Preferred cuisines |
| `mealTypePreferences` | string[]          | Preferred meal types |
| `spiceTolerance`      | string            | Spice tolerance level (e.g., MEDIUM) |

### `usernames` Collection — Schema

| Field   | Type   | Description                        |
|---------|--------|------------------------------------|
| `uid`   | string | User ID that owns this username |

### `teams` Collection — Schema

| Field               | Type            | Description                          |
|---------------------|-----------------|--------------------------------------|
| `id`                | string          | Team ID                              |
| `name`              | string          | Team name                            |
| `leaderId`          | string          | Leader user ID                       |
| `members`           | string[]        | Member user ID list                  |
| `createdAt`         | Timestamp       | Team Creation time                   |
| `currentlyOpenPoll` | string / null   | Currently open poll ID               |
| `lastMealPoll`      | string          | Latest poll result (food name)       |

### `polls` Collection — Schema

| Field               | Type                 | Description |
|---------------------|----------------------|-------------|
| `teamId`            | string               | Identifier of the team that created this poll |
| `teamName`          | string               | Team name |
| `pollTitle`         | string               | Title of the poll |
| `duration`          | number               | Poll duration in minutes |
| `startedTime`       | Timestamp            | Timestamp indicating when the poll began |
| `status`            | string               | Poll current status |
| `phase`             | string               | Current poll phase |
| `allCandidates`     | object[]             | Full list of generated menu candidates |
| `candidates`        | string[]             | Candidate names used in voting |
| `phase1Votes`       | map<string,string[]> | Mapping of user ID to their selected candidates in Phase 1 |
| `phase2Candidates`  | string[]             | Candidates list that advances to Phase 2 |
| `phase2Votes`       | map<string,string[]> | Mapping of user ID to their selected candidates in Phase 2 |
| `visibleCandidates` | string[]             | Candidates currently displayed to users |
| `lockedInUsers`     | string[]             | Users who have submitted final votes & cannot modify them |
| `resultRanking`     | string[]             | Final ranking of candidates |


---

## Food Database Schema

| Field               | Type            | Description                          |
|---------------------|-----------------|--------------------------------------|
| `food_id`           | string          | Unique identifier for each menu item |
| `name`              | string          | Name of the dish                     |
| `description`       | string          | Short menu description               |
| `cuisine`           | string          | Cuisine type (e.g., korean, western) |
| `ingredients`       | string[]        | Ingredient list                      |
| `spice_level`       | int             | Spice index (0=none, up to 4=spicy)  |
| `meal_type`         | string          | Dish type (e.g., rice-based, noodle-based) |
| `heaviness`         | string          | Meal heaviness (e.g., light, medium, heavy)|
| `nutrition`         | string[]        | Nutritional breakdown: calories, protein, fat, carbs |
| `allergens`         | string[]        | Allergen tags derived from ingredients |
| `dietary_violation` | string[]        | Diet types this item violates       |

---

## Testing Plan
### 1. Architecture & Testing Goal
Our project follows the **MVVM (Model–View–ViewModel)** architecture across the Android client, with a Python Flask backend service. Our testing goal is to verify correctness, robustness, and integration of each layer — from Firebase Firestore logic to the UI voting flow — while maintaining ≥ 80 % statement coverage.

| Layer | Responsibility | Framework | Goal | Coverage |
|------------|---------------|---------------|------------------|------|
| Model | Handles business logic and data operations (e.g., Firestore, repository, data models) | JUnit 4, Mockito | Validate model logic, repository behaviour, and mocked Firestore operations | ≥ 80% |
| ViewModel | Manages UI state, event handling, and connects View ↔ Model | JUnit 4 + Mockito + Kotlin Coroutines Test | Verify LiveData / StateFlow updates, repository interaction, and logic branching | ≥ 80% |
| View (UI Layer) | Jetpack Compose screens, UI state, and navigation triggers | Robolectric (JVM UI tests), Espresso (instrumented) | Confirm UI rendering, interactions, recomposition behavior, and navigation correctness | ≥ 75% |
| System Integration | End-to-end behavior across Auth ↔ Firestore ↔ UI | Espresso Instrumentation Tests | Validate real-device flows: login, team creation, poll, voting, preferences | ≥ 70% |

### 2. Test Coverage Strategy
This section defines how coverage is measured and verified:
- Statement coverage (C₀): target ≥ 80 %.
- Branch coverage (C₁): aim ≥ 70 % for ViewModel logic.
- Automated measurement: Run tests with coverage in Android Studio to generate a JaCoCo HTML report.
- Test sources:
  - **app/src/test/java** → local JVM unit tests (Model tests, ViewModel tests, Robolectric tests for Compose UI logic)
  - **app/src/androidTest/java** → instrumented tests (Expresso UI flows, Navigation tests, End-to-End authentication + Firestore interaction tests)

### 3. Test Execution Schedule
| Phase | When Tests Run | Scope | 
|------------|-----------------------|----------------------|
| Development | Every commit (before push) | Local JUnit tests must pass before new code is pushed |  
| Before Pull Request Merge | Upon PM approval / PR review | Run all unit + integration tests with coverage report | 
| CI Pipeline | On each PR build | Build verification and instrumented tests execution |
| Pre-Demo Release | After feature freeze | Full test suite + coverage snapshot attached |

### 4. Roles & Responsibilities
| Team Member | Main Responsibility | Test Focus | 
|------------|-----------------------|---------------|
| PM | Oversees testing plan execution, monitors coverage report results | Integration / UI flows, coverage tracking |  
| Frontend Dev | Implement unit & integration tests for ViewModel and UI screens | Espresso UI tests, ViewModel logic | 
| Backend Dev | Maintain backend API stability and testability | (No automated Pytest — manual/functional testing only) |
| All Members | Maintain tests for assigned features before merge | Regression testing of previous features |

### 5. Tools & Frameworks
- JUnit 4: Core Unit testing framework
- Mockito + mockito-kotlin: Mocking framework used to create fake FirebaseAuth, Firestore, and repository dependencies
- Kotlin Coroutines Test: Verify suspend functions
- Robolectric: JVM-based testing framework for Jetpack Compose UI logic and Android components without emulator
- Espresso: UI & navigation integration tests
- Truth / Hamcrest: Assertions libraries
- JaCoCo: Coverage report generation

### 6. Results
### a. Unit Testing
<img width="1919" height="580" alt="unit testing result" src="https://github.com/user-attachments/assets/b3a7ba1d-85f7-480d-873a-a3fa34d6664c" />

- **Location**: app/src/test/java
- **Frameworks**: JUnit 4, Mockito, Robolectric, Kotlin Coroutines Test, Truth
- **Purpose**:
  To verify the logical correctness of the Model, ViewModel, and Compose UI logic in isolation, without connecting to Firebase, Android components, or physical/emulated devices.
- **Main Focus Areas**:
  - Verifying ViewModel state transitions, StateFlow emission accuracy, and event handling (poll creation, authentication results, & preference updates).
  - Ensuring correctness of authentication, poll creation, preference updates, and validation rules.
  - Using Robolectric to test Compose UI logic (button click, visibility and state changes, navigation triggers) on the JVM without an emulator.

### b. Integration Testing (Android Instrumented Tests)
| Class | Tests | Failures | Skipped | Duration | Success rate |
|-------|-------|----------|---------|----------|--------------|
| **AuthFirestoreIntegrationTest** | 5 | 0 | 0 | 6s | 100% |
| **FirestoreIntegrationTest** | 8 | 0 | 0 | 10s | 100% |
| **LoginIntegrationTest** | 5 | 0 | 0 | 3s | 100% |
| **ProfileActivityIntegrationTest** | 16 | 0 | 0 | 13s | 100% |
| **PreferencesIntegrationTest** | 6 | 0 | 0 | 6s | 100% |
| **TeamEndToEndIntegrationTest** | 3 | 0 | 0 | 5s | 100% |
| **TeamIntegrationTest** | 12 | 0 | 0 | 13s | 100% |
| **VoteSettingActivityIntegrationTest** | 8 | 0 | 0 | 15s | 100% |

- **Location**: app/src/androidTest/java
- **Frameworks**: AndroidJUnit4, Espresso, Firebase Test SDK
- **Purpose**:
To validate end-to-end interactions among Activities, ViewModels, Firebase Authentication, and Firestore while running on a real Android environment (emulator or device). Integration tests ensure that UI components, business logic, and remote data operations work correctly together, and that workflows such as login, profile editing, team creation, and poll setup behave exactly as expected during real app usage.
- **Main Focus**:
  - **UI → ViewModel → Firestore communication**: Confirming that UI events (button clicks, text input, navigation) correctly trigger ViewModel functions, which then persist or retrieve data from Firestore.
  - **Authentication workflows**: Validating login, logout, session handling, and Firestore document loading after successful authentication.
  - **Profile & Preferences workflows**: Ensuring editing modes, validation rules, saving operations, and UI updates occur correctly with Firestore-backed data.
  - **Team management flows**: Testing team creation dialogs, leader-only permissions, member list display, and accurate loading of team details.
  - **Poll creation & setup**: Verifying title validation, member selection toggles, duration dropdown behavior, and correct Firestore writes for poll documents.
  - **Navigation & UI stability**: Ensuring screens transition cleanly, elements remain visible, and no crashes occur when navigating between Profile, Preferences, Teams, and Vote Setting screens.

---

### **Acceptance Testing**

| # | User Story | Acceptance Criterion|
|---|------------|---------------------|
| 1 | As a first-time user, I want to input my dietary restrictions, allergies, ingredients to avoid, favorite cuisines, and spice preference so that Veato only recommends safe, relevant menus. | When the user completes Step 7 and taps Complete Setup, the system must save all onboarding data and redirect to My Preferences. |
| 2 | As a returning user, I want to review and edit my account info and hard constraints so that future polls keep reflecting my latest requirements. | When the user edits and saves changes, the system must update Firestore and return to View Mode with the new information displayed. |
| 3 | As a user, I want to adjust my current favorite cuisines and spice tolerance without touching my hard constraints so that future rankings reflect my mood. | When the user updates and saves soft preferences, the system must store the changes and use them immediately in future polls. |
| 4 | As a team leader, I want to create teams, invite members by username, and curate the roster so that only the right people participate in polls. | When the leader creates a team or updates team members, the system must save the roster and display the updated list in My Teams. |
| 5 | As a team, we want to run structured meal polls so that everyone can veto unsafe menus, vote, and see a final ranked recommendation. | When the leader starts a poll and members vote or veto, the system must generate top-5 AI menu recommendations and update all devices in real time. |

---