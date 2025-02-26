# Summary

# Draft Requirements

## Having a landing page and being able to register / log in users.

Also this landing page should show what's inside.

## Having an authenticaton system and satisfying following items:
* Users can create accounts / log in
* Having role-based access: regular users, moderators and etc.

## Core Features

### Personal Dashboard
* Users can log waste entries
* Automated progress visualizations (charts, graphs)
* Weekly / Monthly summary reports
* Users can set personal waste challenges and track them
* Achievement panel for encouragement

### Community
* Mass challenges every user can contribute
* Leaderboards based on contributions

### Social & Sharing
* Users can post texts, images or videos
* Comment & like system

### Additional Pages & Functionalities
* Achievement page for users
* Having a moderation system that will allow admins to;
  * Moderate content
  * Create mass challenges
  * Manage user roles

## Technical Requirements
* Frontend: React
* Backend: Java Spring
* Database: MySQL
* Mobile: React Native


# Elicitation Questions

Below are elicitation questions designed to clarify the specifics and boundaries of the project. These questions aim to eliminate ambiguity, prevent effort on unnecessary features, and ensure the final product aligns with customer needs:

### Waste Management Related Questions:
1. What is considered waste / which types of waste should the system track?  
2. Should there be a carbon footprint estimation feature alongside waste tracking?  

### User Interactions Related Questions:
3. What methods should be available for users to input their waste tracking data (manual entry, scanning receipts, etc.)?  

   - Should the platform estimate waste reduction based on product barcodes and shopping receipts?  
   - How should the platform verify the accuracy of self-reported waste tracking data?  
   - What mechanisms should be in place to prevent fraudulent activity in waste tracking?  

4. Should there be a reporting system for users to flag incorrect data entries or abuse?  
5. What social interaction features should be included (forums, messaging, sharing achievements)?  

   - What kind of user-generated content should be allowed (e.g., video guides, blog posts, discussion forums)?  

6. Should users be able to suggest and vote on new challenge ideas? (Any kind of feedback)  
7. Should users be able to share their achievements or progress on social media?  
8. Should users be able to invite friends or family to join? If so, how should the platform encourage users to do so? (Extra reward points, etc.)  
9. Should users have the option to customize the difficulty level of their challenges?  

   - Filters to show desired difficulty level challenges?  
   - Easier challenges to tackle for new users?  

### Rewards/Points System Related Questions:
10. What should the visual progress report include?  
11. What kind of rewards/incentives should there be? (Reward points, t-shirts and accessories, coupons the user can spend in real life, etc.)  
12. Should the rewards system have a tiered structure based on difficulty levels of challenges?  

   - Different rewards for challenges with different difficulty levels?  

13. How should challenges be structured (time-based, goal-based, group - individual)?  
14. Are there leaderboards separate for individual rankings and team rankings?  
15. If team competition is allowed, are rewards distributed equally or will personal contribution inside the team be the determining factor?  
16. What types of gamification elements (badges, streaks, levels) should be included?  
17. Regarding avatars of the users (if there will be any), should there be special avatars which users can unlock as rewards?  
18. Should leaderboards be reset periodically (e.g., monthly, annually) to give new users a chance to compete?  

### App Related Questions:
19. Who will be sharing the tips; the users in a forum-like environment or the app itself as educational quotes?  
20. Who will be making the eco-friendly product recommendations, the app or users?  
21. Should the platform provide real-time notifications for progress updates or new challenges?  
22. How should community challenges be managed?  

   - Should users be able to create their own, or is it the app's responsibility?  

23. How should the platform handle inactive users?  

   - Should there be reminders or re-engagement strategies? (Such as Duolingo bird messages, etc.)  

24. Should there be a mobile-first design approach, or will desktop users be equally prioritized?  
25. Regarding accessibility, what kind of support should the app provide for:  

   - People with visual or hearing impairments?  
   - Elderly people?  



# Specifics of the App

# Boundaries of the App

# **Definition of Users / Audience**  

The users of our platform are individuals who seek to track and reduce their waste. To design an application that effectively supports this audience, we must thoroughly understand their **motivations** and **pain points**. Gaining insight into what drives them and the challenges they face will allow us to shape a platform that aligns with their needs and encourages meaningful engagement.  

---

## **1. The Conscious Consumer**  
**Profile:** Environmentally conscious professionals or students.  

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
User wants to track their waste reduction progress and find sustainable alternatives to frequently used products.  

### **How the System Facilitates the User:**  

**1. Waste Tracking:**  
User logs their weekly waste, categorizing items such as "Plastic bottles (3)," "Food waste (2 lbs)," and "Cardboard boxes (5)."  

**2. Visual Progress Reports:**  
The system generates a trend report, showing a steady decrease in plastic waste over three months, motivating the user.  

**3. Community Engagement:**  
User joins the “Plastic-Free July” challenge, competing with others to minimize single-use plastics.  

**4. Rewards & Incentives:**  
User earns 50 points for maintaining a zero-waste week, which can be redeemed for discounts on sustainable products.  

---

## **Scenario 2: The Competitive Recycler**  

### **Intent:**  
User wants to gamify their waste reduction journey and climb the leaderboard.  

### **How the System Facilitates the User:**  

**1. Gamified Challenges:**  
User views the “Top Waste Reducers This Month” leaderboard and notices they are ranked #10.  

**2. Achievements & Rewards:**  
User earns the "Recycling Master" badge after successfully logging 100 properly sorted recyclable items.  

**3. Community Challenges:**  
User joins a “Recycle Right” challenge, uploading photos of accurately sorted recyclables for verification.  

**4. Social Sharing & Engagement:**  
The system prompts the user to share their progress: *"You just reduced 5 lbs of waste this month! Inspire others by sharing your journey."*  

---

## **Scenario 3: The Curious Newcomer**  

### **Intent:**  
User wants a simple and engaging way to begin their sustainability journey by tracking small steps toward reducing waste.  

### **How the System Facilitates the User:**  

**1. Beginner Challenges:**  
The app suggests an easy starting point: *"Try our ‘One Plastic-Free Day’ challenge!"*  

**2. Guided Learning:**  
User follows a structured "Getting Started" guide, learning about recycling symbols and common mistakes.  

**3. Low-Stakes Tracking:**  
User logs a single-use coffee cup, prompting the system to suggest: *"Next time, bring a reusable mug—many cafés offer discounts for that!"*  

**4. Progress Motivation:**  
After a month, the system notifies the user: *“You’ve saved 12 coffee cups from landfill! That’s the equivalent of keeping one garbage bag out of the waste stream.”*  

## **Scenario 4: The Community Organizer**  

### **Intent:**
Wants to host a neighborhood clean-up and track how much waste is collected.

### **How the System Facilitates the User:**  

**1.Create Group Challenge:**
The organizer sets up “Neighborhood Green Week: Clean-Up Challenge” with a start/end date.

**2.Invitations:**
Invites neighbors through the platform (or shares a unique link on social media or community boards).

**3.Real-Time Tracking:**
As participants log the waste they collect or properly recycle, the system tallies a cumulative total.

**4.Milestone Updates:** 
The platform automatically posts updates to the event feed: “Great job! We’ve collectively gathered 50 lbs of recyclable materials!”

**5.Celebratory Wrap-Up:**
At the end of the challenge, the system sends out badges, discount codes from local eco-friendly businesses, and a final summary of the total impact.
