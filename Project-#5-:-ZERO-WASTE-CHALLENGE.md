# Software Requirements Specification
---
# Table of Contents (will be prepared soon)
---
* Revision History
* Introduction
* Overall Description
* Glossary
* Functional Requirements
* Nonfunctional Requirements

## 1. Summary
The Zero Waste Challenge is a gamified platform designed to help individuals and communities track and reduce waste through goal-setting, friendly competition, and shared sustainability efforts.

---

# Glossary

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

# 2. Functional Requirements

## 2.1 Landing Page & User Registration

### 2.1.1  
The platform shall have a landing page that provides an overview of the Zero Waste Challenge.

### 2.1.2  
The landing page shall include testimonials, success stories, and a call to action such as **"Let's make the world a better place."**

### 2.1.3  
Users shall be able to register and log in through the platform.

---

## 2.2 Authentication System

### 2.2.1  
The authentication system shall allow users to create accounts and log in.

### 2.2.2  
The authentication system shall support third-party authentication via **Google, Facebook, and Apple.**

### 2.2.3  
The authentication system shall support **role-based access**, including regular users, moderators, and administrators.

---

# 3. Core Features

## 3.1 Personal Dashboard

### 3.1.1  
Users shall be able to log their waste entries through the dashboard.

### 3.1.2  
The platform shall provide **automated progress visualizations** in the form of **charts.**

### 3.1.3  
Users shall be able to **customize their visualizations** by selecting specific time ranges and metrics.

### 3.1.4  
The system shall generate **weekly and monthly summary reports on waste entries.**

### 3.1.5  
The platform shall **send these reports via email notifications.**

### 3.1.6  
Users shall be able to **set personal waste reduction challenges** and track their progress.

### 3.1.7  
Personal challenges shall include **deadlines, rewards, and reminders.**

### 3.1.8  
The dashboard shall feature an **achievement panel** to encourage user engagement.

---

## 3.2 Community Engagement

### 3.2.1  
The platform shall support **mass sustainability challenges** that all users can contribute to.

### 3.2.2  
The platform shall have a **leaderboard** to rank users based on their contributions.

### 3.2.3  
The leaderboard shall feature **badges and streak freeze reward** for contributors.

---

## 3.3 Social & Sharing

### 3.3.1  
Users shall be able to **create and share posts** containing **text, images.**

### 3.3.2  
The platform shall support **hashtags** in posts to improve content organization.

### 3.3.3  
Users shall have **personal profiles** displaying **bios and waste reduction statistics.**

### 3.3.4  
Users shall be able to like, comment on, and save posts.

### 3.3.5  
A discussion section shall be available for user interactions.

### 3.3.6  
Users shall be able to follow each other.

### 3.3.7  
Users shall be able to view other users’ profiles.

### 3.3.8  
Following functionality shall be used for user recommendations.

---

## 3.4 Challenge Creation & Moderation

### 3.4.1  
Users shall be able to create custom challenges.

### 3.4.2  
No prior approval shall be required; challenges shall be automatically published.

### 3.4.3  
A reporting system shall be in place for inappropriate challenges.

### 3.4.4  
Platform shall recommend challenges for the users based on their streak and badge count.


---

## 3.5 Notifications and Engagement

### 3.5.1  
Users shall have the option to receive email or in-app notifications.

### 3.5.2  
The system shall trigger emails or notifications encouraging inactive users to return and contribute.

---

## 3.6 User Profile Picture and Title

### 3.6.1  
Users shall be able to upload profile pictures, but avatars shall not be required.

### 3.6.2  
Users shall be able to earn titles and badges that are displayed in discussion forums.

---

# 4. Additional Features & Functionalities

## 4.1 Achievement System

### 4.1.1  
The platform shall provide an **achievement page** where users can view their earned badges.

### 4.1.2  
The platform shall give users badges based on completed challenges and streaks.

---

## 4.2 Sustainability Tips Integration

### 4.2.1  
The platform shall maintain a **database of eco-friendly habits.**

### 4.2.2  
Users shall be able to **submit, like and comment on sustainability tips.**

---

## 4.3 Moderation System

### 4.3.1  
The system shall provide a post moderation feature that enables system administrators to moderate posts, including the ability to delete comments and delete posts.

### 4.3.2  
The content moderation system shall include one or more of the following mechanisms: **manual review, automated flagging, and a reporting system.**

### 4.3.3  
Administrators shall be able to **create and manage mass sustainability challenges.**

### 4.3.4  
Administrators shall be able to **assign and manage user roles.**

---

## 4.4 Cross-Platform Compatibility

### 4.4.1 
The application shall be available on multiple platforms.

---

## 4.5 Accessibility

### 4.5.1 
Accessibility features should be provided as an optional feature.

---

## Technical Requirements(will defined later)
* Frontend: React
* Backend: Java Spring
* Database: MySQL
* Mobile: React Native


# Elicitation Questions

Below are elicitation questions designed to clarify the specifics and boundaries of the project. These questions aim to eliminate ambiguity, prevent effort on unnecessary features, and ensure the final product aligns with customer needs:

## 1. Scope and Core Functionality

### a. Definition of “Waste”  
What categories of waste (e.g., plastic, paper, food, e‐waste) should the system track, and how detailed must the tracking be?

### b. Feature Focus  
Should the platform focus solely on waste reduction, or would you also like to include a carbon footprint estimation?

### c. Waste Data Collection  
How will users provide their waste data—manual entries, receipt scanning, barcode scanning, or other automated methods?

### d. Data Validation  
How important is it for the platform to verify the accuracy of user‐reported waste data, and what methods (e.g., peer review, photo evidence) should we consider?

---

## 2. Gamification and Challenges

### a. Challenge Structure  
Do you envision time‐based or goal‐based challenges? Should there be both individual and team challenges?

### b. Gamification Elements  
What types of gamification elements (e.g., streaks, badges, levels) should be included?

### c. Difficulty Levels  
Should there be different tiers (e.g., easy, moderate, advanced) for challenges, and if so, how should rewards change across these tiers?

### d. Leaderboards  
Do you want separate leaderboards for individuals and teams, and should these reset periodically (e.g., daily, monthly) to keep competition fresh?

### e. Fraud Prevention  
What mechanisms (reporting system, automated checks) should be in place to discourage or detect fraudulent challenge completions?

---

## 3. Rewards and Incentives

### a. Types of Rewards  
What forms of incentives make sense for your audience—digital badges, discount codes, merchandise, points for in‐app perks, etc.?

### b. Distribution of Rewards  
For team competitions, should rewards be shared equally or adjusted based on individual contribution?

### c. Progress Tracking & Visualization  
How would you like progress (toward goals and rewards) to be displayed—charts, progress bars, periodic summaries, or something else?

---

## 4. Community and Social Features

### a. Tips & Eco‐Friendly Recommendations  
Will the app provide its own tips and eco-friendly product suggestions, or should these be user‐generated? If both, how will they be moderated?

### b. User‐Generated Content  
Should users be able to upload resources (videos, blog posts, discussions) for others to learn from, and how will you handle moderation?

### c. Social Interactions  
Which social media features are important—forums, direct messaging, the ability to ‘follow’ users, or share achievements publicly?

### d. Sharing & Referrals  
Should users be able to share their progress or challenge completions on social media, and can they invite friends for bonus points or some kind of referral perks?

---

## 5. Platform Management & Extensions

### a. Community Challenge Management  
Who creates new challenges—admins only, or can users propose and vote on new challenge ideas?

### b. Notifications & Engagement  
How frequently do you want to notify users of new challenges, progress updates, or reminders (e.g., push notifications, emails, etc.)?

### c. Inactive Users  
Should the platform include ‘re‐engagement’ nudges (e.g., emails, app notifications) for users who have been inactive for a while?

### d. Platform Accessibility  
What accessibility features should be built in for visually or hearing‐impaired users and for older adults (e.g., large text, voice commands)?

### e. Cross‐Platform Priorities  
Are we emphasizing a mobile‐first design, or do you anticipate equal usage on desktop/web interfaces?

### f. Avatars and Personalization  
If users have avatars, should they be unlockable/reward‐based, and how central is this to the overall experience?

# Specifics of the App

# Boundaries of the App

# **Definition of Users / Audience**  

The users of our platform are individuals who seek to track and reduce their waste. To design an application that effectively supports this audience, we must thoroughly understand their **motivations** and **pain points**. Gaining insight into what drives them and the challenges they face will allow us to shape a platform that aligns with their needs and encourages meaningful engagement.  

---

## **1. The Conscious Consumer**  
**Profile:** Alex 29, an environmentally conscious professionals or students.  

### **Motivation:**  
- Wants to actively reduce waste but struggles with tracking progress and finding sustainable alternatives.  

### **Pain Points:**  
- Lacks a structured method to measure waste reduction.  
- Uncertain about effective eco-friendly product swaps.  

### **How They Would Use the Platform:**  
- Logs waste to track personal progress.  
- Seeks recommendations for eco-friendly alternatives.  
- Participates in goal-setting and sustainability challenges.  

### **How the System Would Keep the User Engaged:**
- **Environmental Impact Visualization:** The system displays the total waste reduction impact by showing equivalent real-world savings. For example, “You’ve saved 50 plastic bottles so far—that’s enough to fill an entire trash bag!". This can also be done by showing the equivalent number of trees saved from being cut down, or liters of water saved from pollution.
- **Personalized Progress Milestones:** The system notifies users when they hit significant waste reduction milestones, such as “You’ve reduced 20% more waste compared to last month—keep up the great work!”
- **Real-Life Impact Stories:** The system shares stories from other users who have successfully cut their waste, creating motivation and a sense of community.

---

## **2. The Competitive Recycler**  
**Profile:** Individuals who enjoy competition and gamification.  

### **Motivation:**  
- Wants to turn sustainability into a challenge by competing with others.  

### **Pain Points:**  
- Needs consistent motivation to stay engaged in waste reduction efforts.  
- Enjoys a sense of achievement but lacks measurable incentives.  

### **How They Would Use the Platform:**  
- Competes on leaderboards and participates in waste reduction challenges.  
- Earns badges and rewards for milestones.  
- Shares progress and strategies with the community.  

### **How the System Would Keep the User Engaged:**
- **Progress Tracking with Dynamic Rankings:** Users receive updates about their leaderboard standing: “You’re now ranked #7! Just 10 more recycled items to reach the top 5!”
- **Exclusive Rewards for High Achievers:** Users who reach certain milestones (e.g., 100 recycled items) unlock limited-time badges, special profile themes, or exclusive discount codes.
- **Challenge Streaks:** If a user completes multiple challenges in a row, they earn streak bonuses. Example: “10-day recycling streak! Keep it up for a 50-point bonus!”

---

## **3. The Curious Newcomer**  
**Profile:** Students or young professionals new to sustainability.  

### **Motivation:**  
- Interested in becoming more eco-friendly but unsure where to start.  

### **Pain Points:**  
- Overwhelmed by the vast amount of sustainability information.  
- Needs simple, engaging ways to build sustainable habits.  

### **How They Would Use the Platform:**  
- Starts with beginner-friendly challenges.  
- Engages in discussions with experienced members to gain deeper insights.  
- Uses an easy-to-follow waste tracking system to make incremental changes.  

### **How the System Would Keep the User Engaged:**
- **Incremental Goal System:** Users receive easy, progressively harder challenges to build habits:
  - “Try using a reusable bottle for a week—earn 10 points!”
  - “Next step: Cut down single-use plastics for 3 days!”

- **Reminders to help build habits:** Users receive reminders when they haven't logged for 3 days, or a week.

---

# **Scenarios / Use Cases**  

## **Scenario 1: The Conscious Consumer**  

### **Intent:**  
Alex wants to track their waste reduction progress and find sustainable alternatives to frequently used products.  

### **How the System Facilitates the User:**  

**1. Waste Tracking:**  
Alex logs their weekly waste, categorizing items such as "Plastic bottles (3)," "Food waste (2 lbs)," and "Cardboard boxes (5)." He can change his visualization preferences to see his data in different time ranges and metrics.

**2. Progress Reports:**  
The system generates a trend report inside the system and via emails, showing a steady decrease in plastic waste over three months, motivating the user.  

**3. Community Engagement:**  
Alex joins the “Plastic-Free July” challenge, competing with others to minimize single-use plastics.  

**4. Rewards & Incentives:**  
Alex earns 50 points for maintaining a zero-waste week, which can be redeemed for discounts on sustainable products. 

### **Covered Requirements:**
1. **Waste Tracking:**
   - ✅ **(7)** Users shall be able to log their waste entries through the dashboard.  
   - ✅ **(9)** Users shall be able to customize their visualizations by selecting specific time ranges and metrics.  

2. **Progress Reports:**
   - ✅ **(8)** The platform shall provide automated progress visualizations in the form of charts and graphs.  
   - ✅ **(10)** The system shall generate weekly and monthly summary reports on waste entries.  
   - ✅ **(11)** The platform shall send these reports via email notifications.  

3. **Community Engagement:**
   - ✅ **(15)** The platform shall support mass sustainability challenges that all users can contribute to.  

4. **Rewards & Incentives:**
   - ✅ **(12)** Users shall be able to set personal waste reduction challenges and track their progress.  
   - ✅ **(13)** Personal challenges shall include deadlines, rewards, and reminders.  
   - ✅ **(14)** The dashboard shall feature an achievement panel to encourage user engagement.  

---

### **New Suggested Requirements:**
1. **Gamified Points & Redemption System:**  
   - 🔹 **(NEW)** Users shall earn points for achieving zero-waste goals, which can be redeemed for discounts on sustainable products.  

2. **Waste Categorization Feature:**  
   - 🔹 **(NEW)** Users shall be able to categorize their waste into predefined categories (e.g., plastic, food waste, cardboard).  

3. **Challenge Participation Tracking:**  
   - 🔹 **(NEW)** The platform shall track users’ participation in community challenges and display their contributions.   

---

## **Scenario 2: The Competitive Recycler**  

### **Intent:**  
Jordan 35, a competitive person who enjoys gamification and community challenges wants to gamify their waste reduction journey and climb the leaderboard.  

### **How the System Facilitates the User:**  

**1. Gamified Challenges:**  
Jordan views the “Top Waste Reducers This Month” leaderboard and notices they are ranked #10.  

**2. Achievements & Rewards:**  
Jordan earns the "Recycling Master" badge after successfully logging 100 properly sorted recyclable items.  

**3. Community Challenges:**  
Jordan joins a “Recycle Right” challenge, uploading photos of accurately sorted recyclables for verification. In this challenge he can see other person's contributions via hashtags and support the other contributors through likes and comments.

**4. Social Sharing & Engagement:**  
The system prompts Jordan to share their progress: *"You just reduced 5 lbs of waste this month! Inspire others by sharing your journey."*  

**5. Setting Personal Challenges:**
Jordan creates some personal challenges for himself and track his progress in these challenges.

### **Covered Requirements:**
1. **Gamified Challenges:**
   - ✅ **(16)** The platform shall have a leaderboard to rank users based on their contributions.  
   - ✅ **(17)** The leaderboard shall feature badges for top contributors.  

2. **Achievements & Rewards:**
   - ✅ **(22)** The platform shall provide an achievement page where users can view their earned badges.  

3. **Community Challenges:**
   - ✅ **(15)** The platform shall support mass sustainability challenges that all users can contribute to.  
   - ✅ **(18)** Users shall be able to create and share posts containing text, images, or videos.  
   - ✅ **(19)** The platform shall support hashtags in posts to improve content organization.  
   - ✅ **(21)** The platform shall include a comment and like system for user engagement.  

4. **Social Sharing & Engagement:**
   - ✅ **(20)** Users shall have personal profiles displaying bios and waste reduction statistics.  

5. **Setting Personal Challenges:**
   - ✅ **(12)** Users shall be able to set personal waste reduction challenges and track their progress.  
   - ✅ **(13)** Personal challenges shall include deadlines, rewards, and reminders.  

---

### **New Suggested Requirements:**
1. **Photo Verification System for Challenges:**  
   - 🔹 **(NEW)** The platform shall allow users to upload photos for challenge verification, ensuring correct recycling practices.  

2. **Challenge Contribution Display & Interaction:**  
   - 🔹 **(NEW)** Users shall be able to view other challenge participants' contributions and interact with them via likes and comments.  

3. **Social Sharing Encouragement:**  
   - 🔹 **(NEW)** The platform shall prompt users to share their waste reduction progress with their network.  

4. **Custom Personal Challenge System:**  
   - 🔹 **(NEW)** Users shall be able to define specific rules and goals for their personal challenges beyond pre-set options.  

---

## **Scenario 3: The Curious Newcomer**  

### **Intent:**  
Chris 24, who is a college student who is new to sustainability but wants to learn without feeling overwhelmed wants a simple and engaging way to begin their sustainability journey by tracking small steps toward reducing waste.  

### **How the System Facilitates the User:**  

**1. Profile Creation:**
Chris creates a personal profile. His profile will display his bios and statistics in waste reduction.

**2. Beginner Challenges:**  
The app suggests an easy starting point: *"Try our ‘One Plastic-Free Day’ challenge!"*  

**3. Guided Learning:**  
Chris follows a structured "Getting Started" guide, learning about recycling symbols and common mistakes.  

**4. Low-Stakes Tracking:**  
Chris logs a single-use coffee cup, prompting the system to suggest: *"Next time, bring a reusable mug—many cafés offer discounts for that!"*  

**4. Progress Motivation:**  
After a month, the system notifies the user: *“You’ve saved 12 coffee cups from landfill! That’s the equivalent of keeping one garbage bag out of the waste stream.”*  

### **Covered Requirements:**
1. **Profile Creation:**
   - ✅ **(20)** Users shall have personal profiles displaying bios and waste reduction statistics.  

2. **Beginner Challenges:**
   - ✅ **(12)** Users shall be able to set personal waste reduction challenges and track their progress.  
   - ✅ **(13)** Personal challenges shall include deadlines, rewards, and reminders.  

3. **Guided Learning:**
   - ✅ **(23)** The platform shall maintain a database of eco-friendly habits.  
   - ✅ **(24)** Users shall be able to submit, like and comment on sustainability tips.  

4. **Low-Stakes Tracking:**
   - ✅ **(7)** Users shall be able to log their waste entries through the dashboard.  

5. **Progress Motivation:**
   - ✅ **(8)** The platform shall provide automated progress visualizations in the form of charts and graphs.  
   - ✅ **(10)** The system shall generate weekly and monthly summary reports on waste entries.  
   - ✅ **(11)** The platform shall send these reports via email notifications.  

---

### **New Suggested Requirements:**
1. **Beginner-Friendly Guided Challenges:**  
   - 🔹 **(NEW)** The platform shall offer structured beginner challenges to introduce sustainability habits.  

2. **Personalized Sustainability Tips:**  
   - 🔹 **(NEW)** The system shall provide contextual sustainability tips based on users’ logged waste entries.  

3. **Gamified Educational Content:**  
   - 🔹 **(NEW)** The platform shall include an interactive “Getting Started” guide with quizzes or progress tracking.  

4. **Milestone Celebrations & Encouragement:**  
   - 🔹 **(NEW)** The system shall notify users of key sustainability milestones and provide motivational messages.  

## **Scenario 4: The Community Organizer**  

### **Intent:**
Diana 35, an activist who wants to host a neighborhood clean-up and track how much waste is collected.

### **How the System Facilitates the User:**  

**1.Create Group Challenge:**
Diana sets up “Neighborhood Green Week: Clean-Up Challenge” with a start/end date.

**2.Invitations:**
Diana invites neighbors through the platform (or shares a unique link on social media or community boards).

**3.Real-Time Tracking:**
As participants log the waste they collect or properly recycle, the system tallies a cumulative total.

**4.Milestone Updates:** 
The platform automatically posts updates to the event feed: “Great job! We’ve collectively gathered 50 lbs of recyclable materials!”

**5.Celebratory Wrap-Up:**
At the end of the challenge, the system sends out badges, discount codes from local eco-friendly businesses, and a final summary of the total impact.

### **Covered Requirements:**
1. **Create Group Challenge:**
   - ✅ **(15)** The platform shall support mass sustainability challenges that all users can contribute to.  
   - ✅ **(27)** Administrators shall be able to create and manage mass sustainability challenges.  

2. **Invitations:**
   - ✅ **(18)** Users shall be able to create and share posts containing text, images, or videos.  
   - ✅ **(19)** The platform shall support hashtags in posts to improve content organization.  

3. **Real-Time Tracking:**
   - ✅ **(7)** Users shall be able to log their waste entries through the dashboard.  
   - ✅ **(9)** Users shall be able to customize their visualizations by selecting specific time ranges and metrics.  

4. **Milestone Updates:**
   - ✅ **(8)** The platform shall provide automated progress visualizations in the form of charts and graphs.  
   - ✅ **(10)** The system shall generate weekly and monthly summary reports on waste entries.  

5. **Celebratory Wrap-Up:**
   - ✅ **(22)** The platform shall provide an achievement page where users can view their earned badges.  
   - ✅ **(14)** The dashboard shall feature an achievement panel to encourage user engagement.  

---

### **New Suggested Requirements:**
1. **Custom Group Challenge Creation:**  
   - 🔹 **(NEW)** Users shall be able to create and manage their own group sustainability challenges with custom goals and durations.  

2. **Invite & Referral System for Challenges:**  
   - 🔹 **(NEW)** The platform shall generate shareable links for challenge invitations via social media or email.  

3. **Real-Time Leaderboard for Challenges:**  
   - 🔹 **(NEW)** Each challenge shall have a live leaderboard showing top contributors and collective impact.  

4. **Automated Milestone Announcements:**  
   - 🔹 **(NEW)** The system shall automatically post milestone updates to challenge participants.  

5. **Eco-Friendly Rewards Integration:**  
   - 🔹 **(NEW)** The platform shall integrate with eco-friendly businesses to provide rewards such as discount codes for sustainable products.  




