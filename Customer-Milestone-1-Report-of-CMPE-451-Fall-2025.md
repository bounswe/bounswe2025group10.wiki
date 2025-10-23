
# Customer Milestone Report

## 1. Summary of Project Status
The application is successfully deployed and running on a Digital Ocean Droplet. It currently includes several core features that enable users to track, share, and compete in waste reduction efforts through an engaging and community-driven platform.

**Current Features:**
1. Logging of waste and graphical visualization of all recorded data.  
2. Tips section where users can share advice and interact through likes/dislikes.  
3. Challenges section for users to create and join public or private challenges.  
4. Achievements section displaying completed challenges.  
5. Leaderboard page showcasing users’ contributions and promoting friendly competition.  
6. Community page for social interaction through posts, comments, and reactions.  
7. User profiles with editable bios and profile pictures.

### 1.1 Planned Changes Moving Forward
To enhance user engagement, accessibility, and data integrity, several updates and new features are planned for future releases.

**Upcoming Additions:**
- Type-based (e.g., 500 g of plastic, 200 g of metal) and timed (e.g., 1 week, 2 days) challenges.  
- Measures to prevent users from abusing the challenge system.  
- Creation of badges for completed challenges.  
- Verification mechanisms for logged waste entries.  
- Accessibility improvements: dark mode, multilingual support, scalable text, keyboard navigation, and localized date formats.  
- Some way to help users to measuse their weight.  
- Compliance with security and privacy standards for user data.  
- Transparent communication to users about privacy policies.  
- Follow/unfollow system in the community page to view posts from followed users.
- An invite a friend feature to the application for user encouragement.
- Some way to inform users about nearby recycling centers may be added.
- We will change our CO2 emission calculation method to not be reliant on an external API.
- A show password and hide password option can be added to the signup and login pages.


---

## 2. Customer Feedback and Reflections
During this milestone, feedback was received both during the **Customer Feedback Meeting with the TA** and the **Milestone 1 Presentation**. The feedback provided valuable insights into improving the system’s functionality, usability, and overall user engagement.

### 2.1 Summary of Feedback

- The customer suggested adding an **“Invite a Friend”** feature to encourage user participation and community growth.  
- Instead of entering recycled waste by weight (grams), users could select predefined items (e.g., **“1 plastic bottle”**) and let the system handle internal gram calculations.  
- Users could optionally **upload photos** to verify their inputs, though practicality concerns were raised about the reliability of such images.  
- The app could include information about **recycling center locations**, especially for **electronic waste**, with the possibility of extending this to other waste types.  
- The **Tips** section could be expanded to motivate users through varied content and highlight the **financial benefits** of recycling.  
- The **CO₂ emission calculation** could be handled internally with reasonable coefficients instead of relying on an API.  
- A **control mechanism** should ensure that joining multiple challenges does not automatically inflate progress across all challenges.  
- A **verification warning** could be shown if users input unusually large amounts of waste, prompting them to confirm or adjust their entry.  
- Additional usability improvements were also confirmed:  
  - **Dark Mode** support  
  - **Multi-language support**  
  - **Adjustable text size** in settings  
  - **Show/Hide password feature** for sign-in and sign-up pages  

### 2.2 Reflections

The feedback helped the team identify areas where **user convenience** and **data reliability** could be better balanced. While certain suggestions, such as image verification, may pose feasibility challenges, others — like simplified waste entry, clearer feedback mechanisms, and UI personalization — offer practical ways to improve the user experience.  

Following the discussion, the team also refined the **requirement structure** to ensure consistency and clarity, separating functional and non-functional requirements and standardizing terminology (e.g., using *“system”* instead of *“platform”*). These reflections will guide the next development phase, ensuring the project aligns more closely with user needs and customer expectations.

---

## 3. List and Status of All Project Deliverables
<!-- Provide a table or list of deliverables with their current status. Example below: -->

| Deliverable Name | Description | Status (Completed/In Progress/Planned) | Responsible Member |
|------------------|-------------|----------------------------------------|--------------------|
|                  |             |                                        |                    |
|                  |             |                                        |                    |

---

## 4. Evaluation of Deliverables and Impact on Project Plan (Reflection)
<!-- Reflect on the progress and quality of each deliverable.
     Discuss how current progress impacts your project timeline and future milestones. -->

---

## 5. Evaluation of Tools and Processes
<!-- Describe the tools (e.g., GitHub, Jira, Figma, Django, React, etc.) and processes (e.g., Agile, Scrum) you have used.
     Reflect on their effectiveness for collaboration, development, and project management. -->

---

## 6. Requirements Addressed in This Milestone

| Requirement Catagory | Requirement IDs |
|----------------|--------------------|
| Registration and Login System| 1.1.1, 1.1.2, 1.1.3 |
| Personal Dashboard | 1.2.1, 1.2.2(partially), 1.2.6, 1.2.8 |
| Community Engagement| 1.3.1, 1.3.2 |
| Social & Sharing| 1.4.1, 1.4.2, 1.4.4, 1.4.5, 1.4.7, |
| Challenge Creation & Moderation | 1.5.1, 1.5.2, 1.5.3, 1.5.5 |
| User Profile Picture and Title | 1.7.1 |
| Sustainability Tips System | 1.8.1, 1.8.2, 1.8.3(partially) |
| Moderation System | 1.9.1, 1.9.2 |
| Performance | 2.1.1, 2.1.2, 2.1.4 |
| Security-Privacy | 2.2.1, 2.2.2, 2.2.4, 2.2.6 |
| Quality | 2.3.1, 2.3.2, 2.3.3, 2.3.4 |
| Accessibility | 2.4.3, 2.4.4 |
| Interoperability & Portability | 2.5.1, 2.5.2 |
---

## 7. Individual Contributions

| Team Member | Main Contributions |
|--------------|-------------------|
| **Başar Temiz** | Implemented the **admin panel** and **login/signup** functionality in the old codebase. In the new code, implemented **signals** for **A2C (Activity to Content) activity events**, created the **A2C activity event model**, and integrated **Activity Streams 2.0 standards** with an `as2_json` field for standardized event representation. <br><br>Additionally, as the **team leader**, organized **extra team meetings**, created the **Milestone Report draft** ([#331](https://github.com/bounswe/bounswe2025group10/issues/331)), and opened/managed key issues such as the **Activity Event issue** ([#313](https://github.com/bounswe/bounswe2025group10/issues/313)) and **Signal implementation issue** ([#316](https://github.com/bounswe/bounswe2025group10/issues/316)). Completed related PR [#339](https://github.com/bounswe/bounswe2025group10/pull/339). |
|**Umut Şendağ**|- **Responsibilities**: I had the responsibility of revising our sequence and class diagrams according to our newly added requirements. During that I also had the chance to check and review our new requirements with the team to make them compatible with **W2C Standards**. I also had the responsibility of writing the backend function of loggin activities for later use.  <br><br>- **Main Contributions**: Worked on implementing event creation for logging in backend. Also worked on revising our requirements and diagrams. Created issues [#274](https://github.com/bounswe/bounswe2025group10/issues/274), [#276](https://github.com/bounswe/bounswe2025group10/issues/276), [#287](https://github.com/bounswe/bounswe2025group10/issues/287),  [#315](https://github.com/bounswe/bounswe2025group10/issues/315), [#318](https://github.com/bounswe/bounswe2025group10/issues/318), [#319](https://github.com/bounswe/bounswe2025group10/issues/319), [#320](https://github.com/bounswe/bounswe2025group10/issues/320), [#333](https://github.com/bounswe/bounswe2025group10/issues/333), [#334](https://github.com/bounswe/bounswe2025group10/issues/334), [#335](https://github.com/bounswe/bounswe2025group10/issues/335), and [#336](https://github.com/bounswe/bounswe2025group10/issues/336). Closed issues [#318](https://github.com/bounswe/bounswe2025group10/issues/318), [#287](https://github.com/bounswe/bounswe2025group10/issues/287), [#274](https://github.com/bounswe/bounswe2025group10/issues/274), [#336](https://github.com/bounswe/bounswe2025group10/issues/336), and [#340](https://github.com/bounswe/bounswe2025group10/issues/340). <br><br>- **Code-Related Significant Issues**: Writing the **Event Writer** class compatible with the previous **Activity Event** model created by Başar was challenging. It required significant attention and collaboration with him to overcome. Also creating new sequence diagrams for our new requirements took some time and effort. <br><br>- **Non-Code-Related Significant Issues**: Deploying the program required us to create a new **Digital Ocean** account since our old account's free trial was over. For that issue we used my account to deploy our application.<br><br> - **Pull Requests**: Created PR's [#339](https://github.com/bounswe/bounswe2025group10/pull/339), [#341](https://github.com/bounswe/bounswe2025group10/pull/341), [#346](https://github.com/bounswe/bounswe2025group10/pull/346). Merged PR [#339](https://github.com/bounswe/bounswe2025group10/pull/339).<br><br>- **Additional Information**: The reason I both created and merged the PR [#339](https://github.com/bounswe/bounswe2025group10/pull/339) is the changes were already reviewed by one of my friends. However, then I decided it was not a good developing practice to merge my own PR, so on my later PR's I will create the PR and assign one of my friends to merge it.| 
| **Asya Su Şen** | - **Responsibilities**: Responsible for customer feedback, documentation, quality review, and coordination of requirement-related tasks. Also contributed to testing, report writing, and feedback integration for Milestone 1.  <br><br>- **Main Contributions**: Reviewed and summarized the project’s expectation document [#275](https://github.com/bounswe/bounswe2025group10/issues/275) and created Milestone 2 issues while adding them to the roadmap, analyzed the previous project wiki, set up the codebase locally, and contributed to all the labs, milestone reports. Updated requirements and integrated feedback into the documentation, attended pre-milestone planning meetings, and tested the website for bugs.  <br><br>- **Code-Related Significant Issues**: Set up the and on-boarded to the project as a new comer [#281](https://github.com/bounswe/bounswe2025group10/issues/281), searched for bugs and alerted the team before the milestone presentation, opened and reviewed multiple issues to improve code including [#299](https://github.com/bounswe/bounswe2025group10/issues/299), [#300](https://github.com/bounswe/bounswe2025group10/issues/300), [#301](https://github.com/bounswe/bounswe2025group10/issues/301), [#302](https://github.com/bounswe/bounswe2025group10/issues/302), [#303](https://github.com/bounswe/bounswe2025group10/issues/303), [#304](https://github.com/bounswe/bounswe2025group10/issues/304) <br><br>- **Non-Code-Related Significant Issues**: Discussed **W3C Guidelines** and created issues according to it, wrote the [Customer Feedback Meeting Report](https://github.com/bounswe/bounswe2025group10/wiki/Customer-Feedback-Meeting-Notes), merged notes from meetings and presentations into the final **Customer Feedback Summary** in this report, reviewed lab reports [#280](https://github.com/bounswe/bounswe2025group10/issues/280), took [lab meeting notes](https://github.com/bounswe/bounswe2025group10/wiki/Lab2-Meeting-Notes).  <br><br>- **Pull Requests**: Primarily contributed through documentation and issue tracking rather than PRs. No major PR conflicts encountered.  <br><br>- **Additional Information**: I had misunderstood weekly report naming conventions so I had to go ahead and change them even though I had finished them by the deadline