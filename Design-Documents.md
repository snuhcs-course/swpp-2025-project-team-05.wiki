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

## Database Model Schema

### `users` Collection — Schema

| Field                 | Type              | Description |
|-----------------------|-------------------|-------------|
| `uid`                 | string            | User ID (same as document ID) |
| `username`            | string            | User’s name |
| `fullName`            | string            | User’s full name |
| `email`               | string            | Email address |
| `createdAt`           | Timestamp         | Account creation time |
| `lastUpdated`         | Timestamp         | Last profile update time |
| `onboardingCompleted` | boolean           | Whether onboarding is completed |
| `allergies`           | string[]          | List of allergies |
| `avoidIngredients`    | string[]          | Ingredients the user avoids |
| `dietaryRestrictions` | string[]          | Dietary restrictions (e.g., VEGAN) |
| `favoriteCuisines`    | string[]          | Preferred cuisine types |
| `mealTypePreferences` | string[]          | Preferred meal types |
| `portionPreference`   | string            | Portion size preference (e.g., MEDIUM) |
| `spiceTolerance`      | string            | Spice tolerance level (e.g., MEDIUM) |

### `usernames` Collection — Schema

| Field   | Type   | Description                        |
|---------|--------|------------------------------------|
| `uid`   | string | The user ID that owns this username |

### `teams` Collection — Schema

| Field               | Type            | Description                          |
|---------------------|-----------------|--------------------------------------|
| `id`                | string          | Team ID (same asdocument ID)         |
| `name`              | string          | Team name                             |
| `leaderId`          | string          | Leader user ID                        |
| `members`           | string[]        | Member user ID list                   |
| `createdAt`         | Timestamp       | Creation time                         |
| `currentlyOpenPoll` | string / null   | Currently open poll ID                |
| `lastMealPoll`      | string          | Last poll result (food name)          |
| `lastMenu`          | string          | Last selected menu                    |
| `occasionType`      | string          | Type of occasion                      |

### `polls` Collection — Schema

| Field               | Type                 | Description |
|---------------------|----------------------|-------------|
| `teamId`            | string               | ID of the team that owns this poll |
| `teamName`          | string               | Team name |
| `pollTitle`         | string               | Title of the poll |
| `duration`          | number               | Duration of the poll (minutes) |
| `startedTime`       | Timestamp            | Time when the poll started |
| `status`            | string               | Poll status |
| `phase`             | string               | Current phase |
| `allCandidates`     | object[]             | all candidates |
| `candidates`        | string[]             | candidates |
| `phase1Votes`       | map<string,string[]> | Map of userId → chosen candidates (Phase 1) |
| `phase2Candidates`  | string[]             | Candidates that proceed to Phase 2 |
| `phase2Votes`       | map<string,string[]> | Map of userId → chosen candidates (Phase 2) |
| `visibleCandidates` | string[]             | Candidates currently shown to users |
| `lockedInUsers`     | string[]             | Users who cannot change their vote |
| `resultRanking`     | string[]             | Final ranking of candidates |
| `votes`             | map<string,string[]> | Legacy/general vote map (if used) |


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
<img width="600" height="400" alt="Unit Testing Coverage" src="https://github.com/user-attachments/assets/2abe937b-88f3-49b9-8788-e0cab147f3fb" />

- **Location**: app/src/test/java
- **Frameworks**: JUnit 4, Mockito, Robolectric, Kotlin Coroutines Test, Truth
- **Purpose**:
  To verify the logical correctness of the Model, ViewModel, and Compose UI logic in isolation, without connecting to Firebase or actual Android devices.
- **Main Focus**:
  - Verifying ViewModel state transitions, StateFlow emissions, and event handling.
  - Ensuring correctness of authentication, poll creation, preference updates, and validation rules.
  - Using Robolectric to test Compose UI logic (button actions, visibility states, navigation triggers) on the JVM without an emulator.

### b. Integration Testing (Android Instrumented Tests)
<img width="600" height="400" alt="Integration Test" src="https://github.com/user-attachments/assets/53a1387c-b73b-43f0-bfa9-be4e759e4954" />

- **Location**: app/src/androidTest/java
- **Frameworks**: AndroidJUnit4, Espresso, Firebase Test SDK
- **Purpose**:
  Integration testing validates real interactions between components — from ViewModels and Activities to Firestore and Authentication — on an emulator or real device.
- **Main Focus**:
  - Ensure smooth end-to-end communication between frontend and backend.
  - Verify that UI actions trigger correct data operations and Firestore updates.  
  - Confirm that user authentication, profile saving, and team workflows behave correctly in real runtime environments.


<img width="600" height="400" alt="스크린샷 2025-11-30 194744" src="https://github.com/user-attachments/assets/8fcf569d-80b4-433f-b005-59a37d2ed684" />
<img width="600" height="400" alt="스크린샷 2025-11-30 194316" src="https://github.com/user-attachments/assets/b1346799-8701-48b6-872e-cf4f3e2085da" />
<img width="600" height="400" alt="스크린샷 2025-11-30 194411" src="https://github.com/user-attachments/assets/efeebc7c-8be3-4eab-8ac6-e359944026a7" />
<img width="600" height="400" alt="스크린샷 2025-11-30 194621" src="https://github.com/user-attachments/assets/481795bd-d137-47bc-98f7-770f97e23904" />



---

## Classes

| Class | Tests | Failures | Skipped | Duration | Success rate |
|-------|-------|----------|---------|----------|--------------|
| **PreferencesIntegrationTest** | 6 | 0 | 0 | 6s | 100% |
| **ProfileActivityIntegrationTest** | 16 | 0 | 0 | 13s | 100% |
| **TeamIntegrationTest** | 12 | 0 | 0 | 13s | 100% |
| **VoteSettingActivityIntegrationTest** | 8 | 0 | 0 | 15s | 100% |

---

## Test Coverage Highlights

### **PreferencesIntegrationTest (6 tests, 6/6 passed)**
- Navigation to **MyTeams** and **MyProfile** works correctly.  
- Spice tolerance levels and favorite cuisine options display properly.  
- App bar shows **My Preferences** title.  
- Saving preferences updates visible sections.

---

### **ProfileActivityIntegrationTest (16 tests, 16/16 passed)**
- App bar title correctly shown in View Mode.  
- Edit Mode validation:  
  - Edit actions hidden in View Mode  
  - Enter/Exit and Cancel transitions behave correctly  
- Dietary restriction chips visible  
- Profile picture clickable in Edit Mode  
- Back button: one instance only, clickable, no crash  
- Bottom navigation bar:  
  - Always visible  
  - All items unique  
  - Navigation to Preferences / Teams / Profile works  

---

### **TeamIntegrationTest (12 tests, 12/12 passed)**
- Team detail back navigation returns to My Teams list  
- Create Team dialog:  
  - Validates empty team name  
  - Opens/closes normally  
  - Can be opened multiple times  
- Leader-only Start New Poll button visibility validated  
- TopBar & BottomNavigation visible consistently  
- Navigation from MyTeams to Profile/Preferences works  
- Team detail loads and displays basic information  

---

### **VoteSettingActivityIntegrationTest (8 tests, 8/8 passed)**
- Poll creation full-flow validated:  
  - Empty title → no crash  
  - Whitespace-only title → rejected  
  - No members selected → prevents start  
  - All members selected by default  
- Editing title & occasion works  
- UI elements visible  
- Member toggle updates selection state  
- Duration dropdown works properly  

---

## Testing Environment
- **Location:** `app/src/androidTest/java`  
- **Frameworks:** AndroidJUnit4, Espresso, Firebase SDK  
- **Device:** Android Medium_Phone Emulator  

---

### **Acceptance Testing**

| # | User Story | Expected Result |
|---|-------------|----------------|
| 1 | As a new user, I can register and log in securely. | Redirect to main screen |
| 2 | As a user, I can set dietary and cuisine preferences. | Profile saved and retrievable |
| 3 | As a user, I can create or join a team. | Team visible in dashboard |
| 4 | As a team, we can start a voting session. | Voting result calculated |
| 5 | As a team, I can view past menu histories. | History loads correctly |

---