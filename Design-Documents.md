##  Document Revision History
| Version | Date | Author(s) | Key Updates |
|----------|------|------------|--------------|
| 1.1 | Oct 5 2025 | 장세희 | Initial version: Added system architecture, class diagrams, database model, testing plan |
| 1.0 | Oct 1 2025 | 강시온 | Initial version: Added template |

---

## System Design

### **1. High-Level Architecture**

Our application follows the **Client–Server Architecture** with a clear separation between **Frontend**, **Backend**, **External Storage**, and **AI module**.  
The frontend (Android) communicates with the backend (Django REST API) via HTTP using **Retrofit**, while the backend runs on **Amazon EC2**, stores data in **MySQL**, and integrates with **Amazon S3** and **PyTorch-based AI** for model inference.

![System Architecture](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-05/main/docs/Architecture_.png)

#### **External Libraries**
- **Frontend (Android)**
  - Kotlin
  - Retrofit (network communication)
  - Glide (Optional: TBD)
- **Backend (Django)**
  - Django REST Framework
  - MySQL Connector
  - AWS S3
  - PyTorch (AI inference)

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

## Database Model (ER Overview)

| Entity | Attributes | Relationships |
|--------|-------------|----------------|
| **User** | userID, username, credentials | Has many Teams, Ballots |
| **Team** | teamID, teamName, members | Has many TeamMenuHistory |
| **TeamMenuHistory** | teamID, menuName, timestamp | Linked to Team and Users |
| **UserProfile** | userID, constraints, preferences | Has one HardConstraints, one SoftPreferences |
| **Ballot** | ballotID, votes, result | Linked to Candidate and VoteResult |

---

## Testing Plan (Iteration 3+: TBD)

### **Unit & Integration Testing**

| Component | Framework | Coverage Goal |
|------------|------------|----------------|
| ViewModel (MVVM) | JUnit, Mockito | ≥ 80% |
| Repository Layer | JUnit, MockK | ≥ 80% |
| Django Backend APIs | Pytest | ≥ 75% |
| Database (MySQL) | Django TestCase | ≥ 70% |

### **Acceptance Testing**

| # | User Story | Expected Result |
|---|-------------|----------------|
| 1 | As a new user, I can register and log in securely. | Redirect to main screen |
| 2 | As a user, I can set dietary and cuisine preferences. | Profile saved and retrievable |
| 3 | As a user, I can create or join a team. | Team visible in dashboard |
| 4 | As a team, we can start a voting session. | Voting result calculated |
| 5 | As a team, I can view past menu histories. | History loads correctly |

---

