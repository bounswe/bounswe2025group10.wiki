# 1. Revisit Requirements

## 1.1 Requirements Coverage Overview

| Requirement ID | Description | Status | Notes |
|----------------|-------------|--------|-------|
| **RQ-1 (1.2.3)** | Users shall be able to customize their visualizations by selecting specific time ranges and waste types. | In Progress | Time-range & waste-type filters partially implemented; UI integration and backend filtering refinement pending. |
| **RQ-2 (1.2.7)** | Personal challenges shall include deadlines, rewards, and reminders through app notifications. | Not Started | Requires integration with notification service and challenge API. |
| **RQ-3 (1.3.5)** | The system shall implement a badge system consisting of ten distinct categories. | In Progress | Badge structure created; linking to user milestones incomplete. |
| **RQ-4 (1.4.6)** | Users shall be able to follow each other. | Completed | Follow/unfollow API exists and is functional. |
| **RQ-5 (1.4.11)** | Use the related APIs already implemented. | Completed | System features built on top of existing APIs. |
| **RQ-6 (1.9.3)** | The system shall allow users to anonymize their identity on public leaderboards and shared posts. | In Progress | UI toggle & anonymized ID allowed; leaderboard anonymization logic pending. |
| **RQ-7 (1.10.2)** | Notify users when moderated content is removed, including policy reason and appeal steps. | Not Started | Needs moderation pipeline and notification templates. |
| **RQ-8 (1.11.4)** | Users shall have the right to request complete account deletion within 30 days. | In Progress | Deletion endpoint prepared; automatic purge scheduling pending. |
| **RQ-9 (1.11.5)** | Users shall be able to view their own activity history and activities of users they follow. | In Progress | User activity history implemented; feed for followed users partially implemented. |
| **RQ-10 (2.4.2)** | Support scalable text/UI accessibility. | Completed | Scalable typography and theme variables integrated. |
| **RQ-11 (2.5.3)** | Data export in portable format. | Not Started | No mechanism yet for exporting user data (CSV/JSON API needed). |
| **RQ-12 (2.2.10)** | Privacy policy and terms of service with explicit consent. | Not started |Not integrated yet. |
| **RQ-13 (2.2.6)** | Database encryption. | Not Started | Data stored without encryption at rest; research needed for encrypted fields. |

---

## 1.2 Requirements Planned for Final Delivery

The following will be fully implemented by final submission:

- **RQ-1:** Visualization customization with time-range and waste-type filtering  
- **RQ-2:** Personal challenges with deadlines, rewards, and reminder notifications  
- **RQ-3:** Full badge system  
- **RQ-6:** User identity anonymization options for leaderboard 
- **RQ-7:** Moderation notifications with detailed explanations and appeal info  
- **RQ-8:** Full account deletion mechanism 
- **RQ-9:** Activity history and feeds of followed users  
- **RQ-11:** Portable user data export  
- **RQ-13:** Database encryption implementation  

(Completed requirements RQ-4, RQ-5, RQ-10 remain part of final delivery as well.)

---

## 1.3 Unfinished or Deferred Requirements

| Requirement ID | Issue | Root Cause | Planned Action |
|----------------|-------|-----------|----------------|
| **RQ-1** | Waste-type filter & time‐range logic incomplete | Backend queries need parameterized filtering | Finalize DTOs, add params, update frontend UI |
| **RQ-2** | Challenge reminders not wired to notifications | Push notification engine incomplete | Integrate challenge deadlines with reminder scheduler |
| **RQ-3** | Badge triggers not linked to user events | Missing reward condition logic | Create automated rule triggers and API hooks |
| **RQ-6** | Anonymous ID not used in all UI/leaderboards | Leaderboard masking logic incomplete | Standardize anonymized token usage on all screens |
| **RQ-7** | Moderation event not reflected to users | No moderation workflow or templates | Add review logs, send notifications with reason + appeal text |
| **RQ-8** | account deletion | Scheduled task missing | Account deletion schedule not implemented |
| **RQ-9** | “Followed users’ feed” missing full aggregation | Activity queries not optimized | Expand event schema and preload followed user logs |
| **RQ-11** | Export missing | No endpoint/serializer yet | Build API for JSON/CSV export |
| **RQ-13** | Encryption not implemented | Requires research on safe practices | Evaluate pgcrypto or ORM-level encrypted fields |

---

## 1.4 Plan to Address Remaining Requirements

### Technical Tasks Remaining

- Add time-range & waste filters to visualization queries  
- Implement challenge deadline scheduler and app reminder notifications  
- Add badge reward trigger logic  
- Apply anonymized identifier everywhere public data is shown  
- Add moderation logging & templated notification messages  
- Expand activity feed for followed users  
- Build data-export API (JSON + CSV format)  
- Apply database encryption (pgcrypto or ORM encrypted columns)  

---

### Estimated Time Requirements

| Task Category | ETA |
|---------------|-----|
| Visualization Filters | 4–6 days |
| Challenge Notifications | 6–8 days |
| Badge Triggers | 5–7 days |
| Anonymization Logic | 2–3 days |
| Moderation Notification System | 7–10 days |
| Account Purge Scheduler | 6–8 days |
| Activity Feed Aggregation | 5–6 days |
| Data Export API | 4–5 days |
| DB Encryption | 8–12 days |

---

### Responsibility Assignment

| Member Role | Core Responsibilities |
|-------------|----------------------|
| Backend Team | Filtering logic, moderation pipeline, deletion system |
| Backend and Mobile Team | Challenge reminders, scalable text UI, export interface |
| Backend Team | Field encryption, secure storage, compliance |
| Frontend Lead | Anonymous display in UI, badge screens, activity feed pages |

---

### Dependencies & Risks

- Reminder notifications require stable push infrastructure  
- Encryption may require DB migration and compliance checks  
- Data export must respect privacy standards  
- Identity masking must be consistent across all publicly visible data  

---



## 2. Acceptance Test Planning(Mobile)

### Overview

Acceptance tests validate that the Zero Waste Challenge mobile app meets user and stakeholder expectations. Tests are structured around user stories using **Given-When-Then** format to ensure we build the right product.

### Test Structure

Tests are organized by feature area with clear acceptance criteria:

| Feature | Key Acceptance Criteria |
|---------|------------------------|
| **Authentication** | Users can signup, login, logout; sessions persist across app restarts |
| **Waste Tracking** | Users can add waste entries and view history in charts |
| **Community** | Users can view, like, comment on, and report posts |
| **Tips** | Users can view, create, like/dislike, and report tips |
| **Challenges** | Users can view and join challenges |
| **Achievements** | Users can view earned and locked achievements |
| **Leaderboard** | Users can see rankings with their position highlighted |
| **Profile** | Users can view/edit profile, upload picture, update bio |
| **Admin** | Admins can view and moderate reported content |

### Acceptance Criteria Format

Each feature uses Gherkin syntax:

```gherkin
Scenario: Successful login
  GIVEN a registered user on the login screen
  WHEN they enter valid credentials and submit
  THEN they should be redirected to home screen
```

### Test Execution Plan

| Phase | Focus | Participants |
|-------|-------|--------------|
| Alpha | Core functionality | Dev team |
| Beta | All features | Internal testers |
| UAT | User validation | Selected users |
| Release | Final verification | Stakeholders |

### Validation Methods

- **Manual Testing**: Usability, cross-device, visual validation
- **Automated Testing**: Regression, API contracts, performance (Jest + React Native Testing Library)
- **Exploratory Testing**: Time-boxed sessions to find edge cases

### Success Criteria

- Test pass rate > 95%
- Zero critical defects at release
- All stakeholders sign off (Product Owner, UX, Tech Lead, QA)

---


## 3. Current Compliance Status (Standards)

### 3.1.1 Applicable Standards (Mobile)

Standards that are currently satisfied. :
- **WCAG 2.1 AA:** Primary accessibility standard used for color contrast, scalable text, and touch targets.
- **Mobile Platform Accessibility Guidelines:** iOS Human Interface Guidelines (HIG) and Android accessibility guidance (TalkBack / Material accessibility patterns).
- **OWASP Mobile Top 10 / OWASP ASVS basics:** Security hygiene for front-end (avoid leaking tokens in UI, secure network calls).
- **ISO 25010 – Software Quality Model:** Usability, reliability, and maintainability attributes used as high-level QA criteria.
- **IEEE 830 / IEEE 29148:** Requirements specification discipline (traceability & acceptance criteria).
- **Internal Coding & Style Standards:** TypeScript + React Native conventions used in codebase (centralized theme.ts, typography usage, spacing scale).
- **Testing Standards:** Unit + integration testing with Jest/react-native-testing-library.

### 3.1.2 Applicable Standards (Frontend)
List the standards that are currently satisfied. :
- ISO / IEEE / WS standards
- Security standards
- Coding standards
- Design standards

Example:

- ISO 25010 – Software Quality Model  
- IEEE 830 – Requirements Specification  
- OWASP Security Guidelines  
- WCAG Accessibility  
- Internal Coding Standard  

---

### 3.2 Compliance Gaps

Gaps concerning mobile:
- Not all screens updated to WCAG 2.1 AA colors and scalable text
    - Standard: WCAG 2.1 AA
    - Missing: Some screens still use hard-coded colors or fixed fontSize values (contrast / scaling risk)
    - Severity: High (affects text legibility and scaling behavior)

- Partial touch-target coverage
    - Standard: WCAG / Platform Accessibility
    - Missing: Some buttons/interactive elements lacked minHeight/minWidth (>=44pt/48dp) initially; many were fixed, but a full sweep is pending
    - Severity: Medium

- Screen reader labelling and dynamic announcements
    - Standard: WCAG 2.1 (ARIA-like semantics for native apps) & Platform accessibility guidelines
    - Missing: Some images and interactive items need accessibilityLabel, accessibilityRole, and live-region announcements for dynamic content (e.g., chart updates, modals)
    - Severity: High (affects non-visual users)

- Automated checks & CI gating for accessibility
    - Standard: Internal process + WCAG validation best practice
    - Missing: No automated contrast checks / accessibility tests are currently enforced in CI (manual testing is used)
    - Severity: Medium

- Localization & platform-specific text rendering tests
    - Standard: WCAG / Usability (text reflow)
    - Missing: Long strings and translated text have not been fully validated for wrapping/ellipsizing on all screens; header & dropdown issues were found and fixed, indicating more screens may need review
    - Severity: Medium

Identify where compliance is incomplete (Frontend).

For each gap:
- Which standard
- What is missing
- Severity level

---

### 3.3 Compliance Action Plan

How we will close gaps (Mobile):
- Technical Fixes (code-level)
    - Finish migrating all mobile screens to the theme and typography system: ensure no remaining inline fontSize values. Files already updated: HomeScreen, LoginScreen, SignupScreen, CustomTabBar, LeaderboardScreen, ProfileScreen. Remaining target screens: Community, Challenges, Achievements, Tips, Admin panels, and any other screens listed in the repo.
    - Enforce touch targets: Add MIN_TOUCH_TARGET where interactive elements are used. Convert height -> minHeight for flexible layouts.
    - Screen reader labels: Ensure accessibilityLabel, accessibilityRole, and accessibilityHint are present for all custom buttons, images, and important controls. Add a11yProps() helper usage where appropriate.

- Testing Strategy (manual + automated)
    - Unit & Integration: Add/extend Jest tests using @testing-library/react-native to verify presence of accessibilityLabel, that text scales (snapshot at different font scales), and that accessible roles match expectations.
    - E2E: Run one pass of E2E tests (Detox or Appium) simulating enlarged font sizes and verifying no text truncation and that interactions are reachable (tap targets).
    - Manual Accessibility Audit: Perform a focused manual audit (VoiceOver on iOS, TalkBack on Android) for all main flows (Login, Signup, Home, Leaderboard, Profile, create post, chart view). Log issues into tracker with screenshots or screen recordings.
    - User Testing: Schedule 2–3 sessions with users relying on accessibility features (screen readers, large text) to validate end-to-end experience and gather feedback.

Describe how you will close gaps (Frontend):
- Technical fixes
- Documentation
- Validation checks
- Code review policies
- Testing strategy

---

# 4. User Experience (UX) Assessment

## 4.1 Mobile UX Assessment

### 4.1.1 User Feedback Summary - Mobile

UX evaluation was based on feedback collected from:

- **Demo Sessions and Instructor Reviews**
  - Certain user flows include unnecessary steps  
  - Right-to-left (RTL) layout alignment issues  
  - Scalable font sizing works without breaking UI  
  - Some buttons remain too small on compact screens  

- **User Testing Sessions**
  - Missing colorblind-friendly mode  
  - Some areas have insufficient contrast  
  - Error messages not descriptive enough  
  - Visual feedback could be more prominent  

---

### 4.1.2 Identified UX Issues - Mobile

1. Misaligned elements in RTL mode  
2. Lack of a dedicated colorblind accessibility mode  
3. Error messages not descriptive enough and limited visual cues  
4. Font size increase has an upper limit; users want **larger maximum font size**  

---

### 4.1.3 Planned UX Improvements - Mobile

- **Error Handling Refinement**  
  Provide clearer, actionable error messages.

- **Accessibility Enhancements**
  - Add **Colorblind Mode**  
  - Improve contrast in **Dark Mode** and **Light Mode**  
  - Maintain scalable font size and **allow even larger maximum font size** without breaking layout  
  - Fix all RTL alignment bugs  

- **Responsive UI Adjustments**  
  Increase button sizes and spacing on small screens.

---

### 4.1.4 UX Goals for Final Delivery - Mobile

- No blocking or critical UI bugs  
- Full mobile compatibility  
- Functional and accessible **Colorblind Mode**  
- Stable **Dark/Light themes** and fully scalable font sizing  
- **Font size can be enlarged further** without layout distortion  
- Fully corrected and consistent **RTL layout** across all screens  

---

## 4.2 Front-End UX Assessment

### 4.2.1 User Feedback Summary – Front-End

UX evaluation was based on feedback collected from:

- **Demo Sessions and Instructor Reviews**
  - Admin activity feeds exist but are **not detailed enough**
  - Activity feed features are **missing for regular users**
  - Current setup is **not scenario-appropriate**
  - CO₂ emission unit on the leaderboard is displayed incorrectly

- **Stakeholder Expectations**
  - Users should be able to see activities of people they follow
  - Activity entries should include richer metadata  
  - Scenarios and related data should be updated
  - Environmental metrics must be consistent and scientifically accurate

---

### 4.2.2 Identified UX Issues – Front-End

1. Admin activity feed is too limited in detail and structure  
2. Activity feed feature is missing for regular users  
3. Does not match scenarios
4. CO₂ emission unit on the leaderboard is incorrect 

---

### 4.2.3 Planned UX Improvements – Front-End

- **Activity Feed Enhancement – Admin**
  - Provide more detailed, structured activity entries  

- **Activity Feed Implementation – User**
  - Add an activity feed for users

- **Data Quality Improvements**
  - Replace placeholder data with scenario-accurate, meaningful examples  
  - Ensure each activity reflects a realistic system event

- **Leaderboard Accuracy Fix**
  - Correct the CO₂ emission unit  
  - Ensure conversion and measurement are scientifically valid

---

### 4.2.4 UX Goals for Final Delivery – Front-End

- Detailed and reliable **activity feeds for both admins and users**  
- Realistic, clear, and context-appropriate data for scenarios  
- Accurate and trustworthy **CO₂ emission metrics**  
- A consistent, intuitive, and informative UI that supports user engagement  

