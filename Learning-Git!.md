# Git Tool Usage

Welcome to our Git wiki page! Here, each contributor will explain how they learned Git, share practical examples, and provide tips for beginners. We hope this page will serve as a guiding resource for anyone who wants to understand and master Git.


### Başar Temiz

I learned Git primarily through YouTube, especially via this helpful tutorial:  
[How to Use Git](https://youtu.be/tRZGeaHPoaw?si=HURdk2djv3fCuzLf)

I was also familiar with Git thanks to various Computer Engineering courses, such as **CMPE230**. During those courses, I explored concepts like branching, which allows me to work on a new feature independently and then merge the completed changes back into the main branch using the `git merge` command.

**For example**:
1. Create a new branch:
   ```bash
   git checkout -b feature/awesome-feature


### Eren Akçin

I learned Git through a combination of online tutorials and hands-on experience in software development projects. One of the most useful resources for me was this interactive Git tutorial:  
[Learning Branching](https://learngitbranching.js.org/)

One interesting Git fact I discovered is that **you can undo almost any mistake** using `git reflog`. This command tracks every action you take in Git, allowing you to recover lost commits, reset to previous states, and even retrieve deleted branches.

**For example**:
1. View the history of recent Git actions:
   ```bash
   git reflog
   ```
2. Reset to a previous commit safely:
   ```bash
   git reset --hard HEAD@{2}
   ```

This has saved me many times when I accidentally committed something wrong.

### Mustafa Ocak

I will learn git and update my notes here.

### Umut Şendağ

I learned git through Youtube tutorials such as [Git and GitHub Tutorial for Beginners
](https://www.youtube.com/watch?v=tRZGeaHPoaw) by Kevin Stratvert and [Git Tutorial for Beginners: Learn Git in 1 Hour](https://www.youtube.com/watch?v=8JJ101D3knE) by Programming with Mosh.

I also had some experience with Git in previous CMPE courses and in my internship. In the previous courses I learned about the concepts of "What is a repository?" and "How to use a repository by commits, pushes, cloning, etc. Meanwhile, during my internship I got to use branches and pull requests.

One useful thing we can use in git is to create a ".gitignore" file in order to make git not track some unnecessary or secret files.

**For Example:**

We can create this .gitignore file in order to make git not track the Images file and a text file named "secret.txt" in the root folder:

```bash
   # Ignores the Images file in the root directory.
   # If we remove the first "/" it would ignore every directory named "Images" in any level
   /Images/
   
   # Ignores the secret.txt directory in root.
   /secret.txt
   ```

Another thing which is useful about arranging issues and/or pull requests is using the projects tab in Github. For example we can create a project for a feature to implement and add relevant issues to that project, adding them to "Todo", "In Progress", "Completed, or some custom columns. (I will organize this text further)

