---
title: "My experience integrating AI into my programming workflow"
last_modified_at: 2026-10-13T13:25:02-05:00
categories:
  - Blog
tags:
  - Post Formats
  - readability
  - standard
---

When it came to AI's applications in programming, I had pretty low expectations for its ability to produce stable code. The nature of AI leads it vulnerable to "hallucinations", or results which have averaged out from a variety of viable outputs, mixing to become something dysfunctional. When it produces images and audio, much of this can be overlooked at a glance, as our perception tends to fill in the gaps until we look closer. However, code is entirely different, as there is no process to fill in the gaps of an algorithm run by a machine. Because of this, AI code is generally deemed to require proof-checking - though this still has value, as generally checking a process is faster than producing one. I recognised the value of turning language into code, and how it can excel at repetitive code with little variance, such as boilerplate. 

However, when it came to producing software, I had reservations about how it would hold up against the amount of information (That is, functional requirements, UI descriptors, edge cases, etc) needed to produce software according to spec. The way I look at it, programming is already the process of defining functionality of Software - by the time you've described the spec to AI (with enough detail that it is close enough), you may as well have written code, in my opinion. This, on top of my scepticism in how it can deal with algorithms, led me to keeping my involvement of AI strictly to a more advanced search-engine to save trawling through forum posts, a pointer to existing solutions, and occasionally for feedback/suggestions on architectural/UX decisions. 

Hearing about the cases where people had used AI models to reverse-engineer existing software (including games) made me appreciate AIs ability to handle complex tasks, which encouraged me to try having AI implement code for a complete project, though I shared concerns with others about this; 
- Reduced understanding of codebase when the design is off-loaded
- Harder to maintain & expand without constraining to an AI model, which may have memory limitations as project size grows
- Faults also appear to be more likely as project size grows, as the model has a wider-range of things to account for, and memory availability can impact code quality

Since I have recently begun working on modular Crates/plugins for the Bevy engine, I decided these would be a good starting point, as they have a well-defined, narrow scope, and I've already put thought into design choices and requirements. 
In order to work around the conerns of using AI, I decided my approach to creating software with AI would be to send it a .zip file containing the following;
1. A markdown document specifying general design guidelines
  - Bevy version to target, a modular, generic system for developers, etc
  - Ask for feedback on features that are missing/out of scope
  - Include README, documentation & examples
2. A markdown document specifying functional requirements
3. A template project folder
4. A markdown document with instructions to follow in this order;
  1. Read each document
  2. Consult me over ambiguity, consequential design choices & edge cases
  3. After finishing consulting, write tests to run against desired feature set
  4. Create project according to template with code that passes tests

Effectively, in this process, my role has changed from Software developer to a client, bringing specifications for another party to implement. However, my experience with programming and time studying the software lifecycle gives me the insight to produce effective, specific functional requirements, consider potential roadblocks and encourage the AI model to use AGILE methodology with myself, and test-driven development for the project. 
This approach deals with many of my concerns;
- Understanding the codebase, as I'm considerably involved in the design process, and have specified for a well-documented code base with a familiar structure
- Large scope overwhelming model memory, as I keep it to modular, self-contained systems
- Faulty code, test-driven development encourages defining functional requirements early and provides a means to test them. This leaves much of the proof-checks to ensuring tests cover edge cases, are implemented correctly, adhere to the API and actually pass. 

I've mostly implemented an Items & Inventory plugin over the course of a few weeks, and I decided I would compare this to Claude's attempt to create a project according to the same spec. 
What took me dozens, maybe over a hundred hours of design considerations & implementation, took Claude approximately 25 minutes (Not including the five hour break due to usage limits.) 
Where I (and likely many other passionate programmers) could often get engrossed in the details of implementation, it often leaves comments, documentation and examples neglected. But these are important for both new developers and old, who may not have touched the codebase in some time. 
As I check through the tests I can see they are also comprehensive, sometimes excessively so, testing features of Bevy itself (Which has its own independent tests), rather than of the plugin itself at times. These obsolete tests I manually remove, but any revisions I want to make for consistent issues that appear in AI projects can be added to the design guidelines I include in the .zip folder in the future, so my workflow with AI with improve iteratively as I continue to use it. 

While I have some mixed feelings regarding AI's role in damaging the job market for junior programmers (such as myself) and removing some of the human creativity in programming, it has great potential for acting as a tool to speed up development in tedious implementation or partially established designs, helping make complex project faster and more feasible, particularly for small teams/solo developers. As an aspiring indie game developer, this is exciting as there is a lot of work in programming a game, and with the help of AI it will make larger scopes more feasible, and help deal with burnout implementing systems of which the design is already mostly considered. 