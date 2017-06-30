# Guide for new developers

Great, the interview process is finally over and you have arrived at the office. Anytime soon someone will take you to your desk, introduce you to your new team and to your new project. You are freaking out. Everything is new, everything is different. Fear not, youngling! You now have this guide, and it's purpose is to welcome you to Linio.

So. Welcome!

## About this guide

At Linio, we value proactivity. We're self-improving, self-disciplined and we don't wait to be told what to do. This is good, but comes with a cost: it's quite hard for new people to find their way. And this is the reason why we wrote this handbook.

We wanted a quicker way to introduce people to our culture and disseminate the company knowledge. We try to make this book as interesting and exciting as possible, but that's quite hard. So, if you don't like something, or if you think something is wrong, or if you want to include some information... do it now!

## What about my setup?
HR is probably setting up your account on Office 365. Meanwhile, let's talk about the tools that the Linio Technology team uses: All of our code is tracked on GitHub. Which should not be a surprise to you by now. And our communications are on Slack. Ask your technical leader to add you to those systems.

You are free to use whatever operating system you want. Just remember that our production systems run Linux (looking at you, case-insensitive file systems!). You are also free to use any IDE you want.

## I got my first task!
That's exciting! You are probably cloning the repository right now, starting your favorite editor and you can't wait to start coding. But hold your horses! Before you type your first line of code to destroy that ticket, you have to ask yourself a few things:

* Is there a coding standard that i should follow?
* Is there a specific way i should write my commit messages?
* Gee, do they organize the branches in a specific way?

Yes, yes and yes! First of all, you can find all of our coding standards in [this repository](https://github.com/LinioIT/linio-standards). It contains rules and guidelines for writing code in all languages that we use at Linio. In that same repository you will also find rules and tips on how to write a commit message.

Now, when it comes to branch and release management, that's specific to each project. Mostly because each project has teams of different sizes, with different responsibilities and different focuses. To sum it up, each project is different. You should check with your technical leader on how to organize your branches, how to rebase, etc.

## I'm ready for my first line
Alright, let's do this. Your editor is ready, the repository was cloned. You spent several minutes navigating through the codebase, asked the senior developer for a few directions and you have managed to find the bug. You know the solution. All you need is to transform that thought into a line of code, commit and then submit a pull request. But wait! Ask yourself:

* Is there a unit test for this part of the codebase? If there is, why don't you try to reproduce the bug by creating a new test? Then all you have to do is to make the test green. If such a test does not exist, why don't you try to create one?
* How does my new code fit the existing architecture? Does it match the code surrounding it? Is it in the right place?
* Maybe my new code could benefit from reusing existing code? Where i could find that?
* Or maybe my new code be reused?
* Are my variable names consistent? Can i read the code block and understand what it's doing?

## What if i screw up?
Good! We all do. In fact, if you did not screw up, there's something wrong. What really matters is your attitude towards failure and this is the chance for you to understand how we deal with failures.

The first step is to admit the mistake. Your assumptions were wrong. Good, now let's understand why? What went wrong and what did you expect to see? Still can't see? Then talk to someone. The guy next to you. The senior developer. The guys grabbing a cup of coffee. The #general Slack channel. *Listen*.
