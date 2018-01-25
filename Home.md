### to do
* code example: behaviortree from wikipedia
* threading in c++
* perhaps box2d code example 
* git commands

### Table of Contents  
[Introduction](#introduction)
* [Motivation for creating a Wiki](#motivation)
* [Technical background](#background) 

[Creating new knowledge](#creating)
* [How to bring robotics forward?](#bringroboticsforward)
* [How to publish a paper](#publishapaper) 
* [Writing in English](#writinginenglish)

[Projects from the past](#projectspast)
* [What problems are already solved?](#solved)
* [Artificial Intelligence](#ai)
* [ Useful programming tools](#programmingtools) 

[Possible directions for research](#directions)

[Weblinks](#weblinks)



<a name="introduction"/></a>
# Introduction
<a name="motivation"/></a>
## Motivation for creating a Wiki
This Wiki has the obligation to identify major research literature for programming a robot. The goal is, to leave out much information as possible. Not the creation of new knowledge is desired, but a knowledge selection. Even the content here in the wiki itself, should be reduced in future.

More than 50M papers are listed at Google Scholar. Additional, many robotics blog are available at the internet. On the website of major universities are also presentations and thesis available which are not included in the Google Scholar directory but in the normal websearch and every day new papers are created by the community. If we believe Researchgate and Academia.edu, the future wil be, that even non-academics are uploading their papers to the internet and citing each other. I can't see a lack of information, but an information explosion. For the keyword “Robotics”, Google Scholar finds 2M papers and the term “neural networks” results into 1.6M documents. Surely, it is possible to write another paper and upload the idea to one of the preprint servers on the internet, but this wouldn't solve the problem. What is the problem? It is not, of how to build robot. This is written in the paper which are already out there. .The problem is, what information is relevant which exists today.

What is ontopic? Everything which cites relevant literature which is already out there. This can be a paper from Google Scholar or a normal weblog. It must be important and should not increase the chaos. In case of doubt, an information isn't relevant and can be deleted. I think the original Wikipedia is a good role model. The admins there are deleting much and early. The aim is not to promote yet another robotics paper, but to aggregate existing information into a much broader perspective.

<a name="background"/></a>
## Technical background
Creating a wiki from scratch is not as easy as writing a blog. In the past, the “Wikispaces” provider was a place for free Wikis in the internet. But their service is no longer available for free. The Wikia space is a community devoted to Femdom topics like Starwars and Simpson, which is interesting to read but has nothing to do with engineering. Wikipedia itself has reached a very high standard, especially in the area of Artificial Intelligence, but their target audience is the public. Inside Wikipedia, most authors are non-technicians.

After searching a bit around in the internet, I figured out that github has per default the feature for creating a wiki inside in addition to a programming project. The wiki is not so advanced like a mediawiki installation, but for simple purposes it is more than sufficient. So my idea is, to give it a chance and build a wiki from scratch.



<a name="creating"/></a>
# Creating new knowledge
<a name="bringroboticsforward"/></a>
## How to bring robotics forward?
1. imagine a complicated task, for example pick&place with an arduino robotarm an object.
2. try out a possible solution which has to do with Artificial Intelligence for example Neural networks or Reinforcement Learning
3. In nearly all cases the solution will not work. This results into frustration.
4. Write a paper about the issue, and explain what is going wrong
5. repeat the process with another task, and a new solution

<a name="publishapaper"/></a>
## How to publish a paper
The Lyx textprocessor is the most advanced tool for academic writing. In contrast to Google Docs, it supports hyphenations, floating figures and the text can be entered offline. For getting the standard scholarly look, select the column mode and use the font Computer Modern Roman. At the end of the document, the bibtex-compatible reference list must be insert. Sometimes, Lyx crashes. I have no idea why, perhaps it runs more smoothly under MS-Windows.

After converting the document into the PDF format, it can be uploaded to Academia.edu. The service is not perfect, but it is the best available. The prediction is, that the paper will never get be cited, because it is not in the Google Scholar directory. And if the paper is not in that directory, no other author will find it and so it will get no citations. That is a tragedy, but as a reparation, a normal Google websearch for “site:academia.edu mypaper” will find the document and the file can be downloaded by other users of Academia.edu.

The writing style of an academic paper should be oriented on prose, that means natural colloquial speech is enough. If the text has no references to other sources, it is not a problem. In case of doubt it is good idea to leave out any citations. They can be inserted later or never. The own paper is not Wikipedia, so no admin will press the deletion button. Nice looking graphics and mindmaps can be created with the “dia” software which is opensource like Lyx. The software is available for all major operating system and can export a file to the .svg vector format.

<a name="writinginenglish"/></a>
## Writing in English
Non-native speaker are in trouble, because their English is on the level of globish English. This language has not more than 1000 words, and if the speaker isn't an expert for grammar, this will lowering the quality further. But, writing a paper in globish is better, than use any other language. The good news is, that the writing skills are increasing dramatically with practice. That means, even if someone has never before written an essay in English he needs not more than 6 months to be great in that language.

A simple but effective hint for beginners is to nver stop writing, and if the spellchecker marked a word as an error, the best option is to ignore it, and write the paper up to the end. Only at the end of the text, the spelling errors should be corrected, so the writing workflow remains stable. If during writing down a sentence some word is unknown, then an bilingual “German to English” dictionary is a great help. Other dictionaries like English-to-English, or English-to-german are useless in daily practice. A word by Word translation works surprisingly good, the rest is a question of enough practice. Writing as much papers and blog posts as possible in English is a good training.



<a name="projectspast"/></a>
# Projects from the past
<a name="solved"/></a>
## What problems are already solved?
Previous computing researchers have invented the computer itself, programming languages, better hardware and operating systems. From the beginning of 1990s until today a standard setup for a robotics system consists of a microcontroller, a table-sized robotarm, a camera and a workstation in which all components are connected. Every piece of the installation works fine. They are standard-component which are sold by computer manufacturers. Controlling of the robot arm is possible with a joystick and a mouse. The human operator presses buttons, and the robot takes an object.

What is unsolved is everything which goes into the direction of automation. That means, the manual control of the robotarm is the only option the operator has. He has no macro which he can activates, no learning algorithm which can adapt to new situation and it is not possible to program the robot. Sure, the operator can program a sequence of steps, but this would be fixed and is not capable of doing the task robustly again. Manual control the robot arm is economical not practically. It takes longer to pick the object with the robot than doing the same without any computer or robotics.

<a name="ai"/></a>
## Artificial Intelligence
Some researchers in the past have tried out new things for programming robots and virtual characters. Here is a list of some attempts:

* __Jack virtual human__ (norman badler et. al)
* __Twig, an open-source procedural character animation system__
Horswill, I. D. (2009). Lightweight procedural animation with believable physical interactions. IEEE Transactions on Computational Intelligence and AI in Games, 1(1), 39-49.

* __DMP__ (Stefan Schaal)
* __Poeticon++__
Yang, Y., Guha, A., Fermüller, C., & Aloimonos, Y. (2014, November). Manipulation action tree bank: A knowledge resource for humanoids. In Humanoid Robots (Humanoids), 2014 14th IEEE-RAS International Conference on (pp. 987-992). IEEE.

* __SIMBICON finite state machine for walking__
Yin, K., Loken, K., & Van de Panne, M. (2007, August). Simbicon: Simple biped locomotion control. In ACM Transactions on Graphics (TOG) (Vol. 26, No. 3, p. 105). ACM.

* __OpenAI gym toolbox for reinforcement learning__
Brockman, G., Cheung, V., Pettersson, L., Schneider, J., Schulman, J., Tang, J., & Zaremba, W. (2016). OpenAI gym. arXiv preprint arXiv:1606.01540.
* __Inverse Reinforcement Learning__
 Atkeson, C. G., & Schaal, S. (1997, July). Robot learning from demonstration. In ICML (Vol. 97, pp. 12-20).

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

__Man computer symbioses__
* Head-up display
* Computer based Training
* interactive control

__Language__
* Walkthrough Tutorial in textual format
* language grounding
* natural language instructions

__Neural Networks__
* PCA mocap, osciallator
* neural networks

__AI Scripting__
* Behavior Trees
* AI Scripting

__Modelling__
* Object oriented programming
* ontology, "RDF-triple"
* motion primitive, "curriculum learning"
* PDDL domain-modelling
* BDI cognitive architecture

__misc__
* video surveillance
* procedural animation
* inverse reinforcement learning
* grounding reinforcement learning


<a name="weblinks"/></a>
# Weblinks
* Markdown online editor, <https://jbt.github.io/markdown-editor/>
* Openwetware "lab wiki", <https://openwetware.org/wiki/Main_Page>