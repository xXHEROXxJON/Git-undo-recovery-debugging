<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Git Undo, Recovery, and Debugging

**Project Link:** [View Project](https://nextwork.ai/projects/2a174c0b-492b-472c-b8de-11c58f71253a)

**Author:** Jonathon Davila

---

![](https://nextwork.ai/hopeful_purple_peaceful_turkey/uploads/2a174c0b-492b-472c-b8de-11c58f71253a_g4cvohgl)

## Project Overview: Mastering Git Recovery and Debugging

### What this project set out to achieve

In this project, I'm learning how to revert, recover, do a cherry-picked hotfix, and complete a bisect. By learning this I will gain the skills to fix any issues or breaks in code that may occur.

## Setting Up the Repository and Environment

### Goals for this setup step

In this step, I'm setting up my Git, GitHub and Curosor app, so that I can test and try out this lessons recovery instructions.

![Setting Up the Repository and Environment](https://nextwork.ai/hopeful_purple_peaceful_turkey/uploads/2a174c0b-492b-472c-b8de-11c58f71253a_g1082umq)

### Configuring Git for this project

I configured a second file to add to my repository where I will practice the recovery steps.

## Building a Meaningful Commit History

### Why a rich history matters for practice

In this step, I'm building individual commits in my new file to practice undo and recovery commands

![Building a Meaningful Commit History](https://nextwork.ai/hopeful_purple_peaceful_turkey/uploads/2a174c0b-492b-472c-b8de-11c58f71253a_rxiot185)

### The value of granular commits

I committed separately because it is easier to single out which commits I need to do which command on.

## Undoing Mistakes Safely with Reset and Revert

### Approach to undoing bad commits

In this step, I'm learning how to use two seperate undo commands one for a local history and the other for a public history undo.

### Reset vs. revert: choosing the right tool

I would use git reset when undoing a local file change and git revert when a commit has already been shared or pushed.

## Recovering Lost Commits with Git Reflog

### Simulating and recovering from data loss

In this step, I'm simulating a hard reset, which simulates losing all my work. I am doing this so that I can prove nothing is actually lost and can be recovered.

![Recovering Lost Commits with Git Reflog](https://nextwork.ai/hopeful_purple_peaceful_turkey/uploads/2a174c0b-492b-472c-b8de-11c58f71253a_k4mtf1ce)

### How reflog sees what git log cannot

Git reflog can find the lost commit because it shows all the positions HEAD has been in.

![Recovering Lost Commits with Git Reflog](https://nextwork.ai/hopeful_purple_peaceful_turkey/uploads/2a174c0b-492b-472c-b8de-11c58f71253a_quljmadv)

## Cherry-Picking a Hotfix Across Branches

### Setting up the cherry-pick scenario

In this step, I'm setting up a branch with feature work and a bug fix so that I can practice how to cherry-pick only the fix commit

![Cherry-Picking a Hotfix Across Branches](https://nextwork.ai/hopeful_purple_peaceful_turkey/uploads/2a174c0b-492b-472c-b8de-11c58f71253a_glkgbt5x)

### When cherry-pick beats a full merge

I would use cherry-pick instead of merge because merge will pull in all commits which could still have unfinished work. Cherry-pick allows the hot fix commit to be applied to main.

## Hunting Down a Bug with Git Bisect

### Binary search through commit history

In this step, I'm using git bisect to find a bug within a series of commit by using a binary search

### Identifying the first bad commit

Git bisect identified the commit with the message 'Add logging config' as the first bad commit. This was hard to find manually because the commit message didn't mention changing the server port—the bug was hidden inside an unrelated commit alongside the logging section.

## Tagging a Release for CI/CD Readiness

![Tagging a Release for CI/CD Readiness](https://nextwork.ai/hopeful_purple_peaceful_turkey/uploads/2a174c0b-492b-472c-b8de-11c58f71253a_2r1c7yrq)

### Annotated vs. lightweight tags

In this project extension, I learned that annotated tags are meant for releases and store tagger name, date, and a message while lightweight tags are for private labeling

## Reflections and Wrap-Up

### Key tools and concepts from this project

The key tools I used include reset, revert, cherry-picl, bisect, and tags. Key concepts I learnt include ultimatley nothing is lost or couldnt be changed back to a previous commit.

### Time and challenges

This project took me approximately an hour. The most challenging part was learning all the new commands and how they function. Also trying to remember all the flags and what they do

### Looking ahead

I did this project today to learn how to undo changes within Git. Another skill I want to learn is mastering flags and other commands
