# Requirements

## Table of Contents
- [Revision History](#revision-history)
- [Introduction](#introduction)
- [Overall Description](#overall-description)
- [Glossary](#glossary)
- [Functional Requirements](#functional-requirements)
- [Nonfunctional Requirements](#nonfunctional-requirements)
- [Technical Requirements](#technical-requirements)

---

## Revision History
| Version | Date       | Description                   |
|---------|-----------|-------------------------------|
|         |           |                               |

---

## Introduction

### Software Requirements Specification

#### 1. Summary
The Zero Waste Challenge is a gamified platform designed to help individuals and communities track and reduce waste through goal-setting, friendly competition, and shared sustainability efforts.

---

## Overall Description

### Boundaries of the App
*(No additional details were originally provided under this heading. The boundaries are implied throughout the document.)*

### Definition of Users / Audience
The users of our platform are individuals who seek to track and reduce their waste. To design an application that effectively supports this audience, we must thoroughly understand their **motivations** and **pain points**. Gaining insight into what drives them and the challenges they face will allow us to shape a platform that aligns with their needs and encourages meaningful engagement.

*(See the [Use Cases](#) document for detailed user profiles and scenarios.)*

---

## Glossary

- **waste**  
  All materials or items that are no longer needed or wanted, such as bottles, paper trash, food waste or other disposable items that are quantifiable by number.

- **"role-based access"**  
  An access control mechanism where user permissions are determined by assigned roles (e.g., regular user, moderator, administrator).

- **"automated progress visualizations"**  
  System-generated graphical representations that show a user's waste reduction or sustainability progress over time.

- **"charts and graphs."**  
  Visual elements (bar charts, line graphs, pie charts, etc.) used to illustrate data in a clear and easily interpretable manner.

- **"weekly and monthly summary reports on waste entries."**  
  Periodic recaps that detail a user's logged waste (e.g., amount and type) over a specified timeframe.

- **"send these reports via email notifications."**  
  The platform’s capability to automatically dispatch summary reports to users’ email addresses.

- **"set personal waste reduction challenges"**  
  A feature that allows users to define individual goals or targets for minimizing their waste within a certain period.

- **"achievement panel"**  
  A section of the user interface displaying badges and other recognitions earned by the user.

- **"mass sustainability challenges"**  
  Large-scale events or initiatives in which multiple users collaborate or compete to achieve shared environmental objectives.

- **"leaderboard"**  
  A ranking system that displays and compares user performance or contributions (e.g., top waste reducers).

- **"badges and rewards"**  
  Visual tokens that are granted to users for completing certain tasks or reaching milestones.

- **"create and share posts"**  
  The functionality allowing users to publish content (e.g., updates, achievements, or questions) on the platform.

- **"hashtags"**  
  Keywords prefixed with a ‘#’ symbol, used to categorize content and facilitate discovery of related posts.

- **"personal profiles"**  
  Dedicated pages for each user, displaying personal details, achievements, and other relevant information.

- **"bios and waste reduction statistics."**  
  Profile elements that show a short user description (bio) alongside data reflecting the user’s impact or progress in reducing waste.

- **"achievement page"**  
  A dedicated section where users can view their accumulated badges, rewards, or progress milestones in a more detailed format.

- **"database of eco-friendly habits."**  
  A curated collection of sustainable practices that users can adopt or learn from.

- **"submit, like and vote on sustainability tips."**  
  A feature allowing users to contribute new eco-friendly ideas and endorse tips suggested by others.

- **"moderation system"**  
  A set of tools and processes for overseeing user-generated content, ensuring it adheres to community guidelines.

---

## Functional Requirements

### 2.1 Landing Page & User Registration

**2.1.1**  
The platform shall have a landing page that provides an overview of the Zero Waste Challenge.

**2.1.2**  
The landing page shall include testimonials, success stories, and a call to action such as **"Let's make the world a better place."**

**2.1.3**  
Users shall be able to register and log in through the platform.

---

### 2.2 Authentication System

**2.2.1**  
The authentication system shall allow users to create accounts and log in.

**2.2.2**  
The authentication system shall support third-party authentication via **Google, Facebook, and Apple.**

**2.2.3**  
The authentication system shall support **role-based access**, including regular users, moderators, and administrators.

---

# 3. Core Features

## 3.1 Personal Dashboard

**3.1.1**  
Users shall be able to log their waste entries through the dashboard.

**3.1.2**  
The platform shall provide **automated progress visualizations** in the form of **charts.**

**3.1.3**  
Users shall be able to **customize their visualizations** by selecting specific time ranges and metrics.

**3.1.4**  
The system shall generate **weekly and monthly summary reports on waste entries.**

**3.1.5**  
The platform shall **send these reports via email notifications.**

**3.1.6**  
Users shall be able to **set personal waste reduction challenges** and track their progress.

**3.1.7**  
Personal challenges shall include **deadlines, rewards, and reminders.**

**3.1.8**  
The dashboard shall feature an **achievement panel** to encourage user engagement.

---

## 3.2 Community Engagement

**3.2.1**  
The platform shall support **mass sustainability challenges** that all users can contribute to.

**3.2.2**  
The platform shall have a **leaderboard** to rank users based on their contributions.

**3.2.3**  
The leaderboard shall feature **badges and streak freeze reward** for contributors.

---

## 3.3 Social & Sharing

**3.3.1**  
Users shall be able to **create and share posts** containing **text, images.**

**3.3.2**  
The platform shall support **hashtags** in posts to improve content organization.

**3.3.3**  
Users shall have **personal profiles** displaying **bios and waste reduction statistics.**

**3.3.4**  
Users shall be able to like, comment on, and save posts.

**3.3.5**  
A discussion section shall be available for user interactions.

**3.3.6**  
Users shall be able to follow each other.

**3.3.7**  
Users shall be able to view other users’ profiles.

**3.3.8**  
Following functionality shall be used for user recommendations.

---

## 3.4 Challenge Creation & Moderation

**3.4.1**  
Users shall be able to create custom challenges.

**3.4.2**  
No prior approval shall be required; challenges shall be automatically published.

**3.4.3**  
A reporting system shall be in place for inappropriate challenges.

**3.4.4**  
Platform shall recommend challenges for the users based on their streak and badge count.

---

## 3.5 Notifications and Engagement

**3.5.1**  
Users shall have the option to receive email or in-app notifications.

**3.5.2**  
The system shall trigger emails or notifications encouraging inactive users to return and contribute.

---

## 3.6 User Profile Picture and Title

**3.6.1**  
Users shall be able to upload profile pictures, but avatars shall not be required.

**3.6.2**  
Users shall be able to earn titles and badges that are displayed in discussion forums.

---

# 4. Additional Features & Functionalities

## 4.1 Achievement System

**4.1.1**  
The platform shall provide an **achievement page** where users can view their earned badges.

**4.1.2**  
The platform shall give users badges based on completed challenges and streaks.

---

## 4.2 Sustainability Tips Integration

**4.2.1**  
The platform shall maintain a **database of eco-friendly habits.**

**4.2.2**  
Users shall be able to **submit, like and comment on sustainability tips.**

---

## 4.3 Moderation System

**4.3.1**  
The system shall provide a post moderation feature that enables system administrators to moderate posts, including the ability to delete comments and delete posts.

**4.3.2**  
The content moderation system shall include one or more of the following mechanisms: **manual review, automated flagging, and a reporting system.**

**4.3.3**  
Administrators shall be able to **create and manage mass sustainability challenges.**

**4.3.4**  
Administrators shall be able to **assign and manage user roles.**

---

# Nonfunctional Requirements

## 4.4 Cross-Platform Compatibility

**4.4.1**
The application shall be available on multiple platforms.

---

## 4.5 Accessibility

**4.5.1**
Accessibility features should be provided as an optional feature.

---

## Technical Requirements

*(Will be defined later.)*

- **Frontend:** React  
- **Backend:** Java Spring  
- **Database:** MySQL  
- **Mobile:** React Native  

