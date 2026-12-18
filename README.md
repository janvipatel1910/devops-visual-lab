# DevOps Visual Lab

An interactive, step-by-step visual course for DevOps beginners, created by Janvi Patel as part of my DevOps learning journey.

**Live site:** https://janvipatel1910.github.io/devops-visual-lab/

## What's inside

### 12 visual modules
Lifecycle, Linux, Networking, System design, Git, Shell scripting, AWS, Docker, Kubernetes, CI/CD (Jenkins), Terraform and Monitoring, in course order.

Each module has:
- an **isometric diagram** that changes at every step, with arrows, labels and a moving "packet"
- the **real command** for each step, with a Copy button, and a "What you'll see" console box
- live numbers that change as you step through (for example desired vs running pods)
- **audio narration** in a British English voice (female by default; any voice on your device can be chosen)
- a **real-life example** and a **"Try it yourself"** task to run on your own computer
- a **5-question quiz**: score 4 out of 5 to unlock the next module

### Daily Linux practice
A safe Linux terminal simulator in the browser, which also works on a phone. Eight daily missions (moving around, files and `>`/`>>`, permissions, processes, logs, `find`, users and ownership, and a full review). Tasks tick themselves when you type the right command. Errors match real Linux, plus a "Lab tip" for common beginner mistakes. Hints are in English and Gujarati.

### Command Quest (game)
Read a task, type the real command. 94 commands across 8 topics (Linux, Networking, Git, Docker, Kubernetes, CI/CD, Terraform, Monitoring). Each round has 10 questions, 3 lives, bonus points for speed and streaks, and shows the right answer with an explanation when you get one wrong.

## How it works
The whole site is one file, `index.html`: plain HTML, CSS and JavaScript with no build step and no server. It runs on any static host; here it is deployed with **GitHub Pages** from the `main` branch. Progress, quiz results and best scores are saved in your own browser (localStorage).

## How it was built
I designed the course: the topics and their order, the features (quizzes that unlock modules, audio, daily practice, the game) and what each lesson should teach. I used an AI assistant (Claude) as a tool to help write and test the code, reviewed the results, and deployed the site myself with Git and GitHub Pages. I use it for my own daily DevOps practice and keep improving it as I learn each new topic. The course order follows the GeeksforGeeks DevOps tutorial; all explanations and diagrams are original.

## Run it locally
```bash
git clone https://github.com/janvipatel1910/devops-visual-lab.git
cd devops-visual-lab
open index.html        # on a Mac; or just double-click the file
```
