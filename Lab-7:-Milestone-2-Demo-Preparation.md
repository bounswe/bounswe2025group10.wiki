# Demo data strategy
## Overview
Comprehensive mock data generation system using Django management command (`create_mock_data`) that produces realistic, reproducible test/demo data for the Zero Waste application.

## Key Features
- **Curated Content**: 50+ recycling tips, achievements, post captions, and comments themed around sustainability
- **Realistic Relationships**: Activity-based follow network (active users get more followers), natural engagement patterns
- **Reproducible Generation**: Seed support (`--seed=42`) for deterministic output
- **Flexible Modes**: Generate full dataset or target specific types (users, posts, follows, wastes, tips, challenges)
- **Safe Testing**: Dry-run mode (`--dry-run`) validates without persisting
- **Domain Logic**: Waste-type weighted distribution, points/CO₂ calculations, challenge participation

## Usage Examples
```bash
# Full dataset (default: 100 users, 100 posts, 30 tips, etc.)
python manage.py create_mock_data

# Small reproducible test set
python manage.py create_mock_data --num-users=20 --num-posts=30 --seed=42

# Validate without saving
python manage.py create_mock_data --dry-run --seed=test

# Generate only follow relationships
python manage.py create_mock_data --mode=follows --num-users=50
```

## Test Account
Every generation includes: `test_user` / `test@gmail.com` / `test123` with guaranteed followers/following

## Configuration
6 modes (full, users, posts, follows, wastes, tips, challenges) × 10+ CLI options for complete control over data volume and characteristics

## Summary
Our demo data strategy consists of a configurable `create_mock_data` script. It can generate any number of relevant instances of any type that we can specify the type of. This approach allows us to worry less about test data corruption and allows us to have less overhead on data creation. We will keep on improving this script as we develop new features for our application. For specific cases we will resort to adding data manually on top of the generated data for the case; since, automating it would require more overhead than we can afford to.

# Demo cases

    ...

# Demo plan (presentation flow, key scenarios)

## 🧭 Presentation Flow

### 1. 🎤 Introduction (Başar) — *30–35 seconds*
- State the core problem we're solving.
- Explain the objective of the MVP.
- Highlight the main user value in one sentence.
- Briefly outline what the audience will see in the demo.

---

### 2. 🖥️ Front-End Demo — Part 1 (Cenk)
- Walk through the UI using the prepared demo case.
- Showcase the primary user flow:
  - Entering required inputs
  - Triggering the main action or process
  - Displaying results and interactions
- Highlight any UX considerations or design decisions.

---

### 3. 🖥️ Mobile-End Demo — Part 2 (Berkay)
- Continue the demonstration from mobile viewpoint.
- Present the remaining user pathways or alternate views.
- Show additional functionality .
- Emphasize consistency, responsiveness, or component reuse.

---

### 4. ❓ Q&A Session
- Open the floor for questions from the audience.
- Each presenter addresses questions related to their part.
- Summarize key takeaways before closing.

# Status of software requirements compliance

This document provides a comprehensive assessment of the current status of software requirements compliance for Customer Milestone 2. The assessment includes workload estimates for both mobile and web platforms to complete pending requirements.


## 1. Accessibility and W3C Standards:


There are still accessibility related W3C Standards that needs to be implemented e.g. internationalization. The corresponding issues have been opened and waiting for further implementation. 

---
## 2. UX Design:

Following from the W3C standards that will be implemented, some UX design changes will be made, e.g. Dark mode. The corresponding issues have been opened and waiting for further implementation.

---
## 3. Testing & Quality Assurance:

Unit tests are comprehensive for Backend, Frontend and Mobile. These tests can still be expanded, improving the coverage. Integration, E2E (User Workflows), CI/CD Integration with Github Actions or Jenkins need to be implemented. 

---
## 4. Deployment & Infrastructure:

Mobile Dockerfile and .env.example files need some work, which is mandatory for Milestone 2. Similarly for web application docker-compose.yml and .env needs to be reviewed prior to the Demo.  

---



## WORKLOAD SUMMARY

### **To Meet MINIMUM Milestone 2 Requirements:**

| Platform | Critical Tasks | Estimated Time |
|----------|---------------|----------------|
| **Mobile** | Dockerfile, .env.example, 80% test coverage, CI/CD | **3-4 days** |
| **Web** | .env.example, 80% test coverage expansion, CI/CD | **4-5 days** |
| **Backend** | Test coverage expansion, CI/CD setup | **2-3 days** |
| **Total** | All platforms (can be parallelized) | **4-5 days** (with team collaboration) |

---

**Goal**: Complete requirements for Milestone 2 submission

#### **Mobile Team (6-7 days)**
- [ ] Create Dockerfile (1 day)
- [ ] Increase test coverage to 80%+ (1-2 days)
- [ ] Complete .env.example (0.5 days)
- [ ] Test Docker build locally (0.5 days)
- [ ] Document mobile setup in README (1 day)
- [ ] Accessibility improvements (2 days)

#### **Web Team (6-7 days)**
- [ ] Expand test coverage (2-3 days)
  - Add tests for pages without coverage
  - Integration tests for critical workflows
  - Set up coverage reporting with Jest/Vitest
- [ ] Complete .env.example (0.5 days)
- [ ] Update web setup documentation (1 day)
- [ ] Accessibility improvements (2 days)

---

