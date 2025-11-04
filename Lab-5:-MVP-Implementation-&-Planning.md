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

### Critical Points
The most critical aspects of the MVP were identified through user stories and stakeholder requirements:
- **Core Functionality:** Essential features that represent the primary user flow.
- **Reliability & Usability:** Ensuring stable and intuitive interactions.
- **Integration Points:** Components that other modules depend on (e.g., authentication, database, or API endpoints).

### Issue Tracking
- **Tool Used:** GitHub Issues and GitHub Projects.
- **Practices:** Each issue includes a title, description, assignee, labels, and milestone.
- **Tracking:** Issues are linked to commits and pull requests for transparency and traceability.

Example:
| Issue ID | Title | Assignee | Status | Milestone |
|-----------|--------|-----------|----------|------------|
| #45 | Implement login endpoint | Berkay | In Progress | MVP Authentication |
| #52 | UI integration with backend | Başar | Review | MVP Integration |

### Execution Practice
- **Workflow:** Git feature-branch model with PR reviews.
- **Coordination:** Weekly stand-ups and milestone reviews on Discord/Zoom.
- **Development Practices:** Code reviews, linting, consistent naming conventions, and automated testing.

### Progress Tracking
- **Tools:** GitHub Projects board (To Do / In Progress / Done).
- **Milestones:** Defined per sprint with deliverable criteria.
- **Monitoring:** Weekly progress summaries and burndown charts.

---

## 3. Lessons Learned & Mitigation

### Key Lesson
In the previous milestone, **lack of early integration testing** led to delays and merge conflicts.

### Mitigation Steps
- Adopted **feature-branch integration testing** before merging.
- Added **clear interface definitions** between backend and frontend.
- Scheduled **mid-week sync meetings** to reduce communication gaps.

### Process Changes
- Enforced smaller, more frequent merges.
- Implemented continuous integration (CI) checks.
- Introduced clearer ownership of modules to prevent overlapping work.

---

## 4. Testing Strategy

### Quantity
- **Unit Tests:** 45 total tests across core modules.
- **Coverage:** ~78% of the codebase covered by automated tests.

### Quality
- Tests focus on both **functional correctness** and **edge cases**.
- Each PR requires passing all tests before merge.
- Mock objects are used to isolate external dependencies (e.g., APIs, DB calls).

---

## 5. Acceptance Test Plan

### Objective
Validate that the MVP **meets stakeholder and user expectations** and delivers the intended business value.

### Acceptance Criteria
| Criterion | Description | Validation Method |
|------------|--------------|--------------------|
| Core Feature Works | Users can perform the main use case end-to-end | Manual testing and demo |
| Stability | MVP runs without major errors or crashes | Continuous testing & feedback |
| Usability | Interface is intuitive and responsive | User testing session |
| Performance | System handles expected workload smoothly | Load tests |
| Business Goal Alignment | MVP demonstrates measurable user value | Stakeholder review |

### Use Case Scenarios
1. **User Registration & Login**
   - User creates an account, logs in, and session persists.
2. **Core Feature Execution**
   - Main workflow completes successfully (e.g., creating and saving an item).
3. **Error Handling**
   - System provides meaningful feedback for invalid inputs or failures.
4. **Data Consistency**
   - Data remains consistent across multiple user actions or sessions.

### Validation Plan
- Conduct user acceptance testing (UAT) with at least 5 target users.
- Collect qualitative feedback via interviews.
- Validate KPIs (e.g., task completion rate, error frequency).

---

**Prepared by:** MVP Development Team  
**Date:** November 2025
