# Software Requirements Specification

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
| Version | Date       | Description                   | Author|
|---------|-----------|-------------------------------|-------------------------|
|    1.0     |  16.04.2024         |       Created the first draft.                        | Samed, Berkay, Eren
|    1.1     |  18.04.2024   |  Organised and reviewed some requirements. (Not finished yet)| Samed, Toprak, Umut
|    1.2     |  22.04.2024    | Finalised reviewing Functional Requirements. Only Non-Functional Remains. | Samed, Umut
|    1.3     |  22.04.2024    | Written the Non-functional requirements. | Toprak

---

## Introduction

The Zero Waste Challenge is a gamified platform designed to help individuals and communities track and reduce waste through goal-setting, friendly competition, and shared sustainability efforts.

---

## Overall Description


### Definition of Users
The users of our platform are individuals who seek to track and reduce their waste. To design an application that effectively supports this audience, we must thoroughly understand their **motivations** and **pain points**. Gaining insight into what drives them and the challenges they face will allow us to shape a platform that aligns with their needs and encourages meaningful engagement.

*(See the [Use Cases](#) document for detailed user profiles and scenarios.)*

---

## Glossary

- **waste**  
  All recycleable materials or items that are no longer needed or wanted, such as plastic and glass bottles, paper trash etc.

- **"role-based access"**  
  An access control mechanism where user permissions are determined by assigned roles (e.g., regular user, administrator).
  
 - **"administrators"**
	 Users that are permitted to access the administration system(delete posts or comments, create mass challenges, etc.). More details can be found in [4.3](https://github.com/bounswe/bounswe2025group10/wiki/Project-#5-:-ZERO-WASTE-CHALLENGE#43-moderation-system).

- **"automated progress visualizations"**  
  System-generated graphical representations that show a user's waste reduction or sustainability progress over time.

- **"charts and graphs."**  
  Visual elements (bar charts, line graphs, pie charts, etc.) used to illustrate data in a clear and easily interpretable manner.
  
- **"achievement"**



- **"weekly and monthly summary reports on waste entries."**  
  Periodic recaps that detail a user's logged waste (e.g., amount and type) over a specified timeframe.

- **"send these reports via email notifications."**  
  The platform’s capability to automatically dispatch summary reports to users’ email addresses.

- **"set personal waste reduction challenges"**  
  A feature that allows users to define individual goals or targets for minimizing their waste within a certain period.

- **"achievement panel"**  
  A section of the user interface displaying badges earned by the user.

- **"mass sustainability challenges"**  
  Large-scale events or initiatives in which multiple users collaborate or compete to achieve shared environmental objectives.

- **"leaderboard"**  
  A ranking system that displays and compares user performance or contributions (e.g., top waste reducers).

- **"badges"**  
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
  
- **"streak"**
 The ongoing number of consecutive days, weeks, etc. for doing certain activities(logging waste, contributing in forum, etc.).

- **"streak freeze"**
A specific token that users acquired through leaderboard rewards that allows user to keep their streaks for one day when they miss it. 

---

## 1 Functional Requirements

### 1.1 Registration and Login System
**1.1.1**
Users shall be able to register to the platform via selecting an email, username and a password.

**1.1.2**
Users shall be able to login to the platform with either his/her email or username and his/her password.

**1.1.3**
The authentication system shall support **role-based access**, including regular user and administrators.

---
### 1.2 Personal Dashboard

**1.2.1**
Users shall be able to log their waste entries with waste types and appropriate quantities through the dashboard.

**1.2.2**
The platform shall provide **automated progress visualizations** in the form of **charts** to compare their progress in points for different time periods.

**1.2.3**
Users shall be able to **customize their visualizations** by selecting specific time ranges and waste types.

**1.2.4**
The system shall generate **weekly and monthly summary reports on waste entries.**

**1.2.5**
The platform shall **send these reports via e-mail notifications.**

**1.2.6**
Users shall be able to **set personal waste reduction challenges** for waste types and goal quantities, then track their progress in the dashboard.

**1.2.7**
Personal challenges shall include **deadlines, rewards, and reminders through app notifications.**

**1.2.8**
The dashboard shall feature an **achievement panel** to encourage user engagement.

---

## 1.3 Community Engagement

**1.3.1**
The platform shall support **mass sustainability challenges** created by administrators that all users can contribute to.

**1.3.2**
The platform shall have a **leaderboard** that displays total points of users to rank them based on their contributions.

**1.3.3**
The leaderboard shall feature **badges and streak freeze reward** for contributors.

---

## 1.4 Social & Sharing

**1.4.1**
Users shall be able to **create and share posts** containing **text, images.**

**1.4.2** 
The platform shall support **hashtags** in posts to improve content organization.

**1.4.3**
Users shall have **public profiles** displaying **bios and waste reduction statistics.**

**1.4.4**
Users shall be able to like, comment on, and save posts.

**1.4.5**
A discussion section shall be available for user interactions.

**1.4.6**
Users shall be able to follow each other.

**1.4.7**
Users shall be able to view other users’ profiles.

**1.4.8**
Following functionality shall be used for user recommendations.

---

## 1.5 Challenge Creation & Moderation

**1.5.1**
Users shall be able to create custom challenges with a title and a description.

**1.5.2**
No prior approval shall be required from administrators; challenges shall be automatically published.

**1.5.3**
A reporting system with a description shall be in place for inappropriate challenges.

**1.5.4**
Platform shall recommend challenges for the users based on their streak and badge count.

**1.5.5**
Administrators shall be able to **create and manage mass sustainability challenges.**

---

## 1.6 Notifications and Engagement

**1.6.1**
Users shall have the option to receive email or in-app notifications.

**1.6.2**
The system shall trigger emails or notifications after a user becomes inactive for a long time(a week, a month), encouraging inactive users to return and contribute.

---

## 1.7 User Profile Picture and Title

**1.7.1**
Users shall be able to upload profile pictures, but avatars shall not be required.

**1.7.2**
Users shall be able to earn badges that are displayed in their user profiles.

---


## 1.8 Sustainability Tips System

**1.8.1**
The platform shall maintain a **database of eco-friendly habits** to give as tips.

**1.8.2**
Tips shall have a **title and a description text**.

**1.8.3**
Users shall be able to **submit tips, like and comment on sustainability tips.**

---

## 1.9 Moderation System

**1.9.1**
The system shall provide a post moderation feature that enables system administrators to moderate posts, including the ability to delete comments and delete posts.

**1.9.2**
The content moderation system shall include one or more of the following mechanisms: **manual review, automated flagging, and a reporting system.**

---

# 2 Nonfunctional Requirements

## 2 Nonfunctional Requirements

### 2.1 Performance

- **2.1.1**  
  The system shall support at least **10,000 concurrent users** without significant performance degradation.

- **2.1.2**  
  The **response time** for 95% of requests (e.g., logging waste, viewing dashboard) shall not exceed **2 seconds** under normal load conditions.

- **2.1.3**  
  The platform shall generate and deliver **weekly/monthly reports** to users' emails within **30 seconds** of the scheduled time.

- **2.1.4**  
  Mobile and web applications shall load the **dashboard view** in less than **3 seconds** on a standard internet connection (5 Mbps or higher).

---

### 2.2 Security-Privacy

- **2.2.1**  
  All user authentication and data transmissions shall be secured using **HTTPS and TLS 1.2+** encryption protocols.

- **2.2.2**  
  Passwords shall be stored using a **secure hashing algorithm** (e.g., bcrypt or Argon2) with appropriate salting.

- **2.2.3**  
  User data (e.g., waste entries, email addresses) shall not be shared with third parties without explicit user consent.

- **2.2.4**  
  The system shall support **role-based access control**, ensuring that administrative functions are restricted to authorized users only.

- **2.2.5**  
  The platform shall comply with **data protection regulations** such as **GDPR**, including providing users the ability to **delete their account and data** upon request.

---

### 2.3 Quality

- **2.3.1**  
  The system shall maintain **99.5% uptime**, excluding scheduled maintenance windows.

- **2.3.2**  
  New features and updates shall undergo **unit testing (90% coverage)** and **integration testing** before deployment.

- **2.3.3**  
  The mobile and web applications shall maintain **functional consistency** across platforms, with responsive design principles applied.

- **2.3.4**  
  User feedback on bugs or UI issues shall be addressed within **7 business days** after verification.

- **2.3.5**  
  The system shall provide **multilingual support** (starting with English and Turkish), with all user-facing content easily translatable.

---

## Technical Requirements

- **Frontend:** React  
- **Backend:** Django REST Framework  
- **Database:** MySQL  
- **Mobile:** React Native  

