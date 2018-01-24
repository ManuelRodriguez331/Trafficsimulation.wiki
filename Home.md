### Table of Contents  
[Introduction](#introduction)
* [Motivation for creating a Wiki](#motivation)
* [Technical background](#background) 
* [What problems are already solved?](#solved)

[Projects from the past](#projectspast)
* [Artificial Intelligence](#ai)
* [ Useful programming tools](#programmingtools) 

[Possible directions for research](#directions)



<a name="introduction"/></a>
# Introduction
<a name="motivation"/></a>
## Motivation for creating a Wiki
More than 50M papers are listed at Google Scholar. Additional, many robotics blog are available at the internet. On the website of major universities are also presentations and thesis available which are not included in the Google Scholar directory but in the normal websearch and every day new papers are created by the community. If we believe Researchgate and Academia.edu, the future wil be, that even non-academics are uploading their papers to the internet and citing each other. I can't see a lack of information, but an information explosion. For the keyword “Robotics”, Google Scholar finds 2M papers and the term “neural networks” results into 1.6M documents. Surely, it is possible to write another paper and upload the idea to one of the preprint servers on the internet, but this wouldn't solve the problem. What is the problem? It is not, of how to build robot. This is written in the paper which are already out there. .The problem is, what information is relevant which exists today.

This Wiki has the obligation to identify major research literature for programming a robot. The goal is, to leave out much information as possible. Not the creation of new knowledge is desired, but a knowledge selection. Even the content here in the wiki itself, should be reduced in future.

What is ontopic? Everything which cites relevant literature which is already out there. This can be a paper from Google Scholar or a normal weblog. It must be important and should not increase the chaos. In case of doubt, an information isn't relevant and can be deleted. I think the original Wikipedia is a good role model. The admins there are deleting much and early. The aim is not to promote yet another robotics paper, but to aggregate existing information into a much broader perspective.

<a name="background"/></a>
## Technical background
Creating a wiki from scratch is not as easy as writing a blog. In the past, the “Wikispaces” provider was a place for free Wikis in the internet. But their service is no longer available for free. The Wikia space is a community devoted to Femdom topics like Starwars and Simpson, which is interesting to read but has nothing to do with engineering. Wikipedia itself has reached a very high standard, especially in the area of Artificial Intelligence, but their target audience is the public. Inside Wikipedia, most authors are non-technicians.

After searching a bit around in the internet, I figured out that github has per default the feature for creating a wiki inside in addition to a programming project. The wiki is not so advanced like a mediawiki installation, but for simple purposes it is more than sufficient. So my idea is, to give it a chance and build a wiki from scratch.

<a name="solved"/></a>
## What problems are already solved?
Previous computing researchers have invented the computer itself, programming languages, better hardware and operating systems. From the beginning of 1990s until today a standard setup for a robotics system consists of a microcontroller, a table-sized robotarm, a camera and a workstation in which all components are connected. Every piece of the installation works fine. They are standard-component which are sold by computer manufacturers. Controlling of the robot arm is possible with a joystick and a mouse. The human operator presses buttons, and the robot takes an object.

What is unsolved is everything which goes into the direction of automation. That means, the manual control of the robotarm is the only option the operator has. He has no macro which he can activates, no learning algorithm which can adapt to new situation and it is not possible to program the robot. Sure, the operator can program a sequence of steps, but this would be fixed and is not capable of doing the task robustly again. Manual control the robot arm is economical not practically. It takes longer to pick the object with the robot than doing the same without any computer or robotics.

<a name="projectspast"/></a>
# Projects from the past
<a name="ai"/></a>
## Artificial Intelligence
Some researchers in the past have tried out new things for programming robots and virtual characters. Here is a list of some attempts:
* Jack virtual human (norman badler et. al)
* Twig, an open-source procedural character animation system
* DMP (Stefan Schaal)
* Poeticon++ (Yiannis Aloimonos)
* SIMBICON finite state machine for walking (Michiel van de Panne)
* OpenAI gym toolbox for reinforcement learning

<a name="programmingtools"/></a>
## Useful programming tools
The following list is not part of robotics itself, but is necessary to realize a working robot-control-system. Most of these techniques are used in normal game-programming and operating system programming too and they are well documented outside of academia:

* Programming languages: C++, Python
* object oriented programming, Multilevel-Inheritance
* IDE: geany, Eclipse
* C++ Threads
* Physics engine, graphics engine
* versioncontrol git
* pathplanner: navmesh, RRT
* inverse kinematics


<a name="directions"/></a>
# Possible directions for research
All of the following technologies can solve in theory the programming problem of a robot. They are described in literature quite often and are discussed at conferences. Today, it is unclear, which of them are useful and which not. And perhaps some of them has to be combined together. A ranking is not possible, all technologies are relevant:

* Head-up display
* Computer based Training
* Behavior Trees
* Object oriented programming
* video surveillance
* ontology, "RDF-triple"
* natural language instructions
* AI Scripting
* Walkthrough Tutorial in textual format
* PCA mocap, osciallator
* procedural animation
* neural networks
* inverse reinforcement learning
* motion primitive, "curriculum learning"
* grounding reinforcement learning
* language grounding
* PDDL domain-modelling
* BDI cognitive architecture
