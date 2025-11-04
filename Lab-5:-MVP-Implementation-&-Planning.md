# MVP Report

## 1. Goals / Objectives 

### Objectives
- **Deliver a functional MVP** that incorporates the **feedback received from previous milestones** to ensure that the product reflects user expectations and instructor evaluations.  
- **Implement planned enhancements** based on this feedback, including UI/UX refinements, performance improvements, and feature adjustments.  
- **Validate the updated MVP** through user testing and stakeholder review sessions to confirm that the enhancements effectively address previously identified issues.  
- **Ensure continuous feedback availability** within the MVP — user comments, testing outcomes, and observations from prior iterations are documented and accessible for review and traceability.  
- **Lay the groundwork for scalability and maintainability** by adopting improved architectural and testing practices inspired by the lessons learned in earlier stages.

### Integration of Previous Feedback
The previous milestone provided valuable insights regarding usability, system integration, and overall workflow. These have been directly addressed in this MVP:
- **Improved UI Flow:** Navigation and layout have been refined according to user feedback highlighting confusion in earlier prototypes.  
- **Enhanced Responsiveness:** Performance issues noted during the previous demo have been mitigated by optimizing database queries and API response handling.  
- **Error Handling and Feedback:** User-facing error messages have been standardized to provide clearer communication when actions fail.  


### Why These Objectives
These objectives focus on **closing the feedback loop** — turning insights from earlier testing and evaluation into concrete, measurable improvements. This ensures:
- The MVP is **user-validated**, not just feature-complete.  
- Development efforts are guided by **evidence and experience**, not assumption.  
- The project demonstrates **continuous improvement**, a key principle in iterative development.  

### Justification
By integrating prior feedback and executing planned enhancements:
- We ensure that **user pain points are resolved** before moving into larger-scale development.  
- Stakeholders can **verify progress** through visible changes reflecting earlier recommendations.  
- The MVP evolves into a **validated, refined product**, demonstrating responsiveness to feedback and readiness for further expansion.

In summary, the Lab 5 MVP represents an improved, feedback-driven iteration that transforms prior evaluations into tangible enhancements, aligning both technical and user-oriented goals for the next development phase.

## 2. Implementation Plan

### 2.1 Critical Points
Based on our MVP scope and issue distribution, the following critical features were identified from the active GitHub issues.  
These were prioritized according to their **impact on core functionality**, **user experience**, and **alignment with the Software Requirements Specification**.

| Critical Feature | Description | Reason for Criticality |
|------------------|--------------|-------------------------|
| **Community Dashboard & Statistics** | Includes community-level statistics and impact metrics | Central to visualizing environmental impact |
| **Moderation and Filtering System** | Provides filtering tools to manage and maintain healthy discussions | Ensures safe and constructive community engagement |
| **Feedback Notifications** | Delivers user engagement feedback for posts and comments | Improves user retention and interaction |
| **Featured Posts Section** | Highlights top posts to motivate users and showcase sustainability efforts | Increases visibility and participation |
| **Visualization Dashboard** | Adds visual graphs and metrics for both personal and community tracking | Core analytical component |
| **Android Mobile Representation Layer** | Standardizes activity representation for mobile | Ensures cross-platform consistency |

These components have been decided according to feedback we got from our customer meeting. These components collectively form the **core of the MVP**, supporting both **data-driven user motivation** and **community interaction**.

---

### 2.2 Issue Tracking
The team uses **GitHub Projects** for real-time tracking and issue management.  
Each issue includes tags for type, estimated time, and priority.

#### Example Active Issues
| Issue | Estimated Time | Priority | Type |
|--------|----------------|-----------|------|
| [TASK] Add filtering for moderation | 6–12 hours | High | enhancement |
| [TASK] Add Feedback Notifications | 6–12 hours | High | enhancement |
| [TASK] Add featured posts section | 6–12 hours | High | enhancement |
| [TASK] Add Community Level Statistics to Community Dashboard | 6–12 hours | High | enhancement |
| [TASK] Add Community Impact Metrics | 6–12 hours | High | enhancement |
| [TASK] Add visualisations to dashboard | 6–12 hours | High | enhancement |
| [TASK] Android Mobile — Represent User Activities in a Standardized Format | 3–6 hours | High | enhancement |

Each issue specifies:
- **Feature scope** (clearly defined task objective)
- **Time estimate** (for sprint planning)
- **Assignee** (frontend, backend, or mobile team member)
- **Milestone** (linked to current development phase, e.g., MVP or Final Release)

This ensures accountability and traceability of all development efforts.

---

### 2.3 Execution Practice
Once issues are created and tagged, they are **assigned to the appropriate subteam** based on functionality — *Frontend*, *Backend*, or *Mobile*.  
Each subteam is responsible for handling its respective implementation and testing process.

#### Workflow
1. After issue creation, subteams assign issues to members (e.g., frontend developers for visualization or notifications, backend developers for data aggregation, mobile developers for Android features).  
2. Developers create a branch of that task.
3. Development progresses with commits referencing the issue ID.  
4. Pull requests (PRs) are opened and linked to the issue for review.  
5. Code is peer-reviewed and merged into the `dev` branch after successful CI checks.  
6. Upon validation of milestone tasks, changes are merged into `main` for release.

#### Development Environment
- **Frontend:** React (web)  
- **Backend:** Django REST Framework  
- **Mobile:** React Native  
- **Database:** MySQL  
- **Testing:** Jest (frontend), PyTest (backend)  
- **Automation:** GitHub Actions for continuous integration and delivery  
- **Code Quality:** ESLint, Prettier, and Black used to enforce consistent standards  

#### Team Coordination
- Weekly meetings to assess progress and reassign uncompleted tasks  
- GitHub Discussions and Discord for asynchronous collaboration  
- Every PR requires at least **one code review** before merging  
- Cross-team sync ensures consistency between web and mobile components  

---

### 2.4 Progress Tracking
Project progress and team performance are continuously monitored using GitHub’s built-in project tools and regular reporting practices.

| Tracking Method | Description |
|------------------|-------------|
| **GitHub Projects Board** | Columns: *To Do*, *In Progress*, *In Review*, *Done* for all issues |
| **Labels & Estimates** | Used for comparing estimated vs actual completion times |
| **Weekly Progress Reports** | Summarize completed and upcoming issues |
| **Milestone Tracking** | Used to confirm that core MVP requirements are delivered on time |
| **Automated Testing Reports** | CI/CD pipelines verify successful builds after each merge |
| **Instructor Feedback Review** | Implementation adjusted based on milestone evaluation feedback |

This systematic tracking ensures on-time delivery of critical features and maintains code stability throughout development.

---

### ✅ Summary
This implementation plan covers the subset of critical MVP issues directly shown in the provided GitHub screenshots.  
The workflow emphasizes:
- Clear **issue ownership** by subteams (frontend, backend, mobile)  
- **Agile, modular execution** via GitHub branches and CI/CD  
- Consistent **progress evaluation** through milestones and automatic tracking  

Together, these practices ensure that the project proceeds efficiently, transparently, and collaboratively.

## 3. Lessons Learned & Mitigation
### Most Important Lesson Learned

The most important lesson we learned from our previous milestone was the importance of designing user interactions with simplicity and clarity in mind. During the customer presentation, we received feedback emphasizing that certain inputs (e.g. manually entering waste amounts by grams) may feel unintuitive or burdensome for users. This taught us that usability should take precedence over technical precision in an MVP stage, and that small UX design choices can greatly impact user engagement.

### Addressing and Mitigating Issues
To address this, we decided to redesign our waste input mechanism. Instead of requiring users to enter exact weights, we are implementing a predefined item selection system (e.g. “1 plastic bottle,” “1 glass jar”), where the application automatically converts these selections into approximate weights internally.
We also reviewed the remaining feedback items systematically and opened GitHub issues for each point. These were then assigned among team members to ensure that every suggestion received attention. This helped us maintain better traceability and accountability for implementation tasks.

In addition, we are proactively addressing potential data validation issues, such as adding verification prompts for unusually large waste inputs, and introducing control mechanisms to prevent overlapping progress across multiple challenges.

### Process Changes Based on Lessons

Based on the feedback and reflection, we made several adjustments to our workflow:
- We adopted a more user-centered approach when making design decisions, prioritizing practicality and user convenience over technical complexity.
- We improved team discussions and decision-making by reviewing professor/assistant feedback together before implementation, ensuring everyone has a shared understanding of priorities.

---

## 4. Testing Strategy

### Overall Test Statistics

| Component                 | Test Files | Test Cases | Source Files | Coverage Estimate |
| ------------------------- | ---------- | ---------- | ------------ | ----------------- |
| **Backend (Django)**      | 14         | ~125       | 54           | **Good** (60-70%) |
| **Frontend (React)**      | 18+        | ~103       | 32           | **Good** (70-80%) |
| **Mobile (React Native)** | 2          | 2          | 13           | **Poor** (<10%)   |

---

## 4.1. Backend (Django/Python) Testing

### Quantity Metrics

- **Total Test Files:** 14
  - 13 test files in `application/backend/api/tests/`
  - 1 test file in `application/backend/challenges/tests.py`
- **Total Test Cases:** ~125 test methods

  - `test_login.py`: 12 tests
  - `test_posts.py`: 17 tests
  - `test_comments.py`: 7 tests
  - `test_tips.py`: 10 tests
  - `test_wastes.py`: 12 tests
  - `test_achievements.py`: 7 tests
  - `test_profile.py`: 5 tests
  - `test_report_system.py`: 12 tests
  - `test_bio.py`: 6 tests
  - `test_opentdb.py`: 2 tests
  - `test_signals.py`: 10 tests
  - `test_activity.py`: 13 tests
  - `challenges/tests.py`: 14 tests

- **Source Files:** 54 Python files (excluding migrations and tests)
  - API module: 47 files
  - Challenges module: 7 files

### Coverage Areas

#### Well-Tested Components

1. **Authentication & Authorization** (`test_login.py`)

   - User registration (success and failure cases)
   - Login functionality (success and failure)
   - JWT token generation
   - Protected endpoint access
   - Email/username uniqueness validation

2. **Posts System** (`test_posts.py`)

   - Post creation (text, image, both)
   - Post retrieval (all, detail, user-specific)
   - Like/dislike functionality with toggle
   - Save/unsave posts
   - Authentication requirements
   - Missing field validation

3. **Challenges** (`challenges/tests.py`)

   - CRUD operations (list, create, update, delete)
   - Public vs private visibility
   - Admin permissions
   - Challenge participation
   - Enrolled challenges view

4. **Activity Events** (`test_activity.py`)

   - Activity stream generation
   - Filtering (by actor, type, time range)
   - Pagination
   - Visibility controls
   - AS2 API compliance

5. **Signals** (`test_signals.py`)
   - User lifecycle events
   - Post creation/deletion tracking
   - Comment tracking
   - Like/dislike tracking
   - Report tracking
   - Waste tracking
   - Achievement tracking

#### Areas Needing More Coverage

1. **Serializers** - Limited direct serializer testing
2. **Models** - No explicit model validation tests
3. **Services** - Business logic in services layer may be untested
4. **Utils** - Utility functions may lack coverage
5. **Error Handling** - Some edge cases may not be covered

### Quality Assessment

#### Strengths

1. **Comprehensive API Testing**: Most endpoints are tested with multiple scenarios

   - Success cases
   - Failure cases
   - Authentication requirements
   - Permission checks
   - Edge cases (empty data, missing fields, etc.)

2. **Realistic Test Data**: Tests use proper Django test fixtures and factories

3. **Integration Testing**: Tests verify database interactions, not just isolated units

4. **Mocking**: External APIs (OpenTDB, ClimaTIQ) are properly mocked

5. **Test Organization**: Tests are well-organized by feature/domain

6. **Assertions**: Tests include meaningful assertions that verify behavior

#### Areas for Improvement

1. **Coverage Tool Missing**: No `coverage.py` configured in `requirements.txt`

2. **Test Isolation**: Some tests may have dependencies on execution order

3. **Performance Tests**: No performance/load testing

4. **Model Tests**: Direct model validation and method testing is limited

5. **Documentation**: Some test methods lack docstrings explaining what they test

### Estimated Coverage: **60-70%**

---

## 4.2. Frontend (React/Vite) Testing

### Quantity Metrics

- **Total Test Files:** 18+ test files in `application/front-end/zero-waste/src/Tests/`

  - Login tests: 5 files
  - Admin tests: 6 files
  - Page tests: 2 files
  - Component tests: 3 files
  - Leaderboard tests: 1 file
  - Main page tests: 1 file

- **Total Test Cases:** ~103 test statements (`it`, `test`, `describe`)

  - Comprehensive test suites for major components

- **Source Files:** 32 component files (excluding tests)

### Coverage Areas

#### Well-Tested Components

1. **Authentication Flow** (`Login/`)

   - Login page rendering and form submission
   - Signup page validation
   - Protected routes (user and admin)
   - Token management
   - Auth context functionality

2. **Admin Panel** (`Admin/`)

   - User panel rendering
   - Post moderation
   - Comment moderation
   - Challenge management
   - Card components

3. **Main Features**

   - Leaderboard page (comprehensive: 20+ tests)
   - Main page (waste input, tips, chart updates)
   - Community page (posts, modals)
   - Tips page
   - Profile page

4. **Components**
   - Post component
   - Tips component
   - Community component

#### Areas Needing More Coverage

1. **Pages Not Tested**:

   - Achievements page
   - Public Profile page
   - Challenges page (partial coverage)

2. **Utilities**: Helper functions and utilities

3. **Error Boundaries**: Error handling components

4. **Integration Tests**: Full user flows across multiple pages

### Quality Assessment

#### Strengths

1. **Modern Testing Stack**: Uses Vitest with React Testing Library

   - Proper DOM testing
   - User event simulation
   - Mocking capabilities

2. **Comprehensive Mocking**:

   - API calls mocked with axios
   - Auth context mocked
   - Router mocked
   - External dependencies properly isolated

3. **User-Centric Testing**: Tests focus on user interactions and behavior

4. **Accessibility**: Tests use semantic queries (getByRole, getByLabelText)

5. **Async Handling**: Proper handling of async operations with `waitFor`

6. **Edge Cases**: Tests cover loading states, error states, empty states

#### Areas for Improvement

1. **Coverage Reporting**: No coverage tool configured in `package.json`

2. **Snapshot Testing**: No snapshot tests for UI regression detection

3. **E2E Tests**: No end-to-end testing (can be done with Playwright or Cypress)

4. **Visual Regression**: No visual regression testing

5. **Test Coverage**: Some pages and components may be untested

### Estimated Coverage: **70-80%**

---

## 4.3. Mobile (React Native) Testing

### Quantity Metrics

- **Total Test Files:** 2

  - `__tests__/App.test.tsx`
  - `__tests__/Sample.test.tsx`

- **Total Test Cases:** 2

  - Basic rendering test for App component
  - Sample component test

- **Source Files:** 13 files (excluding tests)
  - Screens: 7 files
  - Services: 2 files
  - Utils: 2 files
  - Navigation: 1 file
  - Context: 1 file

### Coverage Areas

#### Minimal Coverage

1. **Basic Rendering**: Only checks that App renders without crashing
2. **No Feature Testing**: No tests for screens, services, or business logic
3. **No Integration Testing**: No tests for navigation flows or API interactions

### Quality Assessment

#### Critical Gaps

1. **No Test Infrastructure**: Jest is configured but barely used
2. **No Screen Tests**: None of the 7 screens are tested
3. **No Service Tests**: API services are untested
4. **No Navigation Tests**: Navigation flow is untested
5. **No Mocking**: No mocks for API calls or native modules

### Estimated Coverage: **<10%**

---

## 4.4. Test Quality Analysis

### What Tests Catch

#### Backend Tests Catch:

- Authentication and authorization bugs
- API endpoint behavior
- Database interactions
- Signal processing
- Serializer validation
- Permission checks
- Edge cases (empty data, invalid input)

#### Frontend Tests Catch:

- Component rendering
- User interactions
- Form validation
- Protected route behavior
- API integration (mocked)
- Loading and error states
- Navigation flows

#### Mobile Tests Catch:

- Only basic rendering (minimal value)

### Real-World Issue Detection

#### Examples of Issues Tests Would Catch:

1. **Authentication Bugs**: Tests verify login/logout flows prevent unauthorized access
2. **Permission Issues**: Tests ensure admin-only endpoints are protected
3. **Data Validation**: Tests catch invalid input handling
4. **State Management**: Frontend tests verify component state changes
5. **API Integration**: Tests verify correct API calls and response handling

#### Examples of Issues Tests Might Miss:

1. **Performance Issues**: No performance testing
2. **Security Vulnerabilities**: Limited security-focused tests
3. **Cross-Browser Compatibility**: Frontend tests run in jsdom, not real browsers
4. **Mobile-Specific Issues**: Mobile app has almost no tests
5. **Integration Issues**: Limited end-to-end testing



---


## 5. Acceptance Test Plan
### a) Scope & Context
### Acceptance testing goal

The goal of acceptance testing for Milestone 2 (main functionality / MVP) is to verify that:

-   The system supports **meaningful, trackable zero-waste behavior** (not just “nice UI”), and
    
-   The implemented features are **useful and understandable** for:
    
    -   **End users** (individual participants who want to improve their sustainability habits), and
        
    -   **Stakeholders** (course customer / teaching staff, and any sustainability-focused “client” role defined in the project).
        

In other words, we want to validate that we are building **the right thing**, not only that it “works technically.”

### In-scope MVP capabilities (this milestone)
For this milestone, the following capabilities are in scope for acceptance testing:

1.  **User registration & login**
	Users will be able to create themselves accounts and login to the system.
        
2.  **Waste logging & visualization**
   Users will be able to log their wastes with verifications and show their progress through a graph.
        
3.  **Joinable challenges**
   Users will be able to join and create public or private challenges and earn rewards upon completion. Challenges will have different types with regulations.
        
4.  **Leaderboard**
  Users will be able to track their progress through leaderboard.
        
5.  **Media page (posts & reactions)**
Users will be able to post on the media section and communicate with other people via posts, dis/likes and comments.
        
6.  **Tips section**
   Users will be able to view, create and react to eco-friendly tips
        
8.  **Reporting & admin functionalities**
   There will be reporting functionalities for inappropriate posts and admins will be able to review and penalize these actions.


### b. Acceptance Criteria

The MVP will be accepted if it enables ordinary users to record, view, and share their zero-waste activities smoothly, and if all main functions operate reliably.

### Functional Goals

-   Users can **register, log in/out**, and retain their session.
    
-   Waste can be **logged** and correctly shown in **graphs** or statistics.
    
-   Users can **browse and join challenges**, and their participation is reflected in challenge data.
    
-   The **leaderboard** updates automatically after each user action.
    
-   The **media page** allows viewing posts and reacting to them.
    
-   The **tips section** displays sustainability tips and accepts reactions.
    
-   **Admin/report pages** show system-wide summaries and allow basic moderation.
-  Users will be able to use **accessibility features** such as dark mode, different languages etc.
    

### User Experience & Quality

-   ≥ 90 % of testers complete key tasks (sign-up, challenge join, waste log, view progress) without help.
    
-   Pages load within 3 s and no critical crashes occur.
    
-   Logging or reacting gives **immediate visible feedback** (updated points, reactions, or charts).
    
-   Average user rating ≥ 4 / 5 for ease of use, clarity, and motivation to continue using the app.
    

### Overall Acceptance

The MVP is considered acceptable when all critical flows above work end-to-end, non-developers can use the system independently, and no blocking defects remain.

### c. Validation Approach


The development team will conduct **unit tests** combined with **manual testing** of all core features and gather **feedback** from the **course instructor and assistants**.

-   Each main functionality — registration and login, waste logging and visualization, challenges, leaderboard, media interactions, tips, and reporting — will be manually tested by the team according to the acceptance criteria.
    
-   Testing will focus on verifying that all user flows work end-to-end, data is displayed correctly, and the interface is understandable without technical guidance.
    
-   After internal manual testing, the MVP will be demonstrated to the instructor and assistants, who will provide qualitative feedback on usability, completeness, and alignment with the project’s intended goals.
    
-   To gain a broader understanding of real user needs, the team will also test the application with **a small group of external users** (e.g., classmates or volunteers) to observe how they interact with the system and to better understand **actual user expectations**.
    
-   All feedback from the instructor, assistants, and external testers will be documented and used throughout the remaining development to refine the user experience and functionality.
 
 ### d. Acceptance Scenarios
Before the milestone presentation, the team will prepare a set of **clear acceptance test scenarios** covering all main functionalities of the Zero Waste Challenge application.  
These scenarios will demonstrate that the system performs as intended and that all key user flows operate smoothly.

-   Scenarios will include tasks such as:
    
    -   Registering and logging into the system
        
    -   Logging waste and viewing related graphs
        
    -   Joining challenges and viewing progress
        
    -   Checking leaderboard updates
        
    -   Interacting with posts and tips
        
    -   Accessing reports and admin pages
        

Each scenario will define **expected behaviors**, **steps**, and **observed results** to confirm that the application works correctly.  
All test cases will be **created and finalized before the milestone presentation** and **documented neatly in the project’s GitHub repository wiki** for transparency and future reference. Later in the milestone presentation those scenarios will be executed through.

The successful completion of these documented scenarios, along with positive feedback from the instructor and assistants, will confirm that the MVP is functioning properly and ready for acceptance.

### e. Acceptance Metrics and Exit Criteria

The MVP will be considered **accepted** when it meets the following measurable conditions:

-   **All planned manual tests** and acceptance scenarios execute successfully without critical errors or missing functionality.
    
-   **Core features** — registration, waste logging and visualization, challenges, leaderboard, media and tips interactions, and reporting — work end-to-end as described in the scenarios.
    
-   **User experience** is consistent: pages load properly, actions give visible feedback, and navigation remains intuitive.
    
-   **Instructor and assistant feedback** confirms that the system functions as expected and fulfills the intended purpose of the milestone.
    
-   Any minor issues found are documented and scheduled for later improvement, with no major defects remaining that block core functionality.
    
Meeting these criteria will mark the **completion and acceptance** of the main functionality milestone (Milestone 2).

---

**Prepared by:** MVP Development Team  
**Date:** November 2025
