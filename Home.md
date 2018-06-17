### Table of Contents  
[Introduction](#introduction)

[Creating new knowledge](#creating)

[Projects from the past](#projectspast)

[Possible directions for research](#directions)

[Technical description](#technical)
* [Learning from demonstration](#learningfromdemonstration)

[Short notes](#notes)

[Annotated Bibliography](#bibliography)


<a name="introduction"/></a>
# Introduction
## Motivation for creating a Wiki
This Wiki has the obligation to identify major research literature for programming a robot. The goal is, to leave out much information as possible. Not the creation of new knowledge is desired, but a knowledge selection. Even the content here in the wiki itself, should be reduced in future.

More than 50M papers are listed at Google Scholar. Additional, many robotics blogs are available on the internet. At websites of major universities are available also presentations and thesis, which are not included in the Google Scholar directory but in normal websearch and every day new papers are created by the community. If we believe Researchgate and Academia.edu, the future wil be, that even non-academics are uploading their papers to the internet and citing each other. I can't see a lack of information, but an information explosion. For the keyword “Robotics”, Google Scholar finds 2M papers and the term “neural networks” results into 1.6M documents. Surely, it is possible to write another paper and upload the idea to one of the preprint servers on the internet, but this wouldn't solve the problem. What is the problem? It is not, of how to build robot. This is already written in the papers which are out. The problem is, what information is relevant which exists today.

What is ontopic? Everything which cites relevant literature which is already out there. This can be a paper from Google Scholar or a normal weblog. It must be important and should not increase the chaos. In case of doubt, an information isn't relevant and can be deleted. I think the original Wikipedia is a good role model. The admins there are deleting much and early. The aim is not to promote yet another robotics paper, but to aggregate existing information into a much broader perspective.

**Contributing to the Wiki**

You want to edit this Wiki? Nope. That is not allowed. The first alternative is to fork the github project and edit the wiki in your own space. The second alternative is to open an issue here in the bugtracker and explain what's wrong with the wiki.

## Technical background
Creating a wiki from scratch is not as easy as writing a blog. In the past, the “Wikispaces” provider was a place for free Wikis in the internet. But their service is no longer available for free. The Wikia space is a community devoted to Femdom topics like Starwars and Simpson, which is interesting to read but has nothing to do with engineering. Wikipedia itself has reached a very high standard, especially in the area of Artificial Intelligence, but their target audience is the public. Inside Wikipedia, most authors are non-technicians.

After searching a bit around in the internet, I figured out that github has per default the feature for creating a wiki in addition to a programming project. The wiki is not so advanced like a mediawiki installation, but for simple purposes it is more than sufficient. So my idea is, to give it a chance and build a wiki from scratch.

## Description of the annotated bibliography
An annotated bibliography is similar to a peer-review process, an overlay journal and a quality control. In the normal internet, this is called a manual created directory, for a example a list of useful blogs. In academia, annotated bibliographies are compiled with the aim to determine which knowledge is relevant. Using a Wiki for this task is possible. That means, many people can edit the Wiki at the same time. Annotated bibliographies are important in a Open Science environment, in which everybody can publish a paper.

The overall workflow for creating knowledge is done in two parts. In the divergent step, new information is produced as pdf-documents and uploaded to a preprint server. Apart from a simple plagiarism check, no further quality judgement is done. Instead, the users are encouraged to produce as much information they can. In a second step, an annotated bibliography is created in a wiki format which is referencing to papers on the preprint server. Here is a strict quality judgement happening, that means, non-sense papers are detected and high-quality information is presented to the reader. The second step is called convergent, because existing information was peer-reviewed and filtered out by experts.


<a name="creating"/></a>
# Creating new knowledge

## How to bring robotics forward?
1. imagine a complicated task, for example pick&place with an arduino robotarm an object.
2. try out a possible solution which has to do with Artificial Intelligence for example Reinforcement Learning
3. In nearly all cases the solution will not work. This results into frustration.
4. Write a paper about the issue, and explain what is going wrong
5. repeat the process with another task, and a new solution

## How to publish a paper
The Lyx textprocessor is the most advanced tool for academic writing. In contrast to Google Docs, it supports hyphenations, floating figures and the text can be entered offline. For getting the standard scholarly look, select the column mode and use the font Computer Modern Roman. At the end of the document, the bibtex-compatible reference list must be insert. Sometimes, Lyx crashes. I have no idea why, perhaps it runs more smoothly under MS-Windows.

After converting the document into the PDF format, it can be uploaded to a preprint server. Either a commercial one which is financed by ads or a institutional repository which is financed by the public. The prediction is, that the paper will never get be cited, because it is not in the Google Scholar directory. And if the paper is not in that directory, no other author will find it and so it will get no citations. That is a tragedy, but as a reparation, a normal Google websearch will find the document and the file can be downloaded by other users.

The writing style of an academic paper should be oriented on prose, that means natural colloquial speech is enough. If the text has no references to other sources, it is not a problem. In case of doubt it is good idea to leave out any citations. They can be inserted later or never. The own paper is not Wikipedia, so no admin will press the deletion button. Nice looking graphics and mindmaps can be created with the “dia” software which is opensource like Lyx. The software is available for all major operating system and can export a file to the .svg vector format.

## Writing in English
Non-native speaker are in trouble, because their English is on the level of globish English. This language has not more than 1000 words, and if the speaker isn't an expert for grammar, this will lowering the quality further. But, writing a paper in globish is better, than use any other language. The good news is, that the writing skills are increasing dramatically with practice. That means, even if someone has never before written an essay in English he needs not more than 6 months to be great in that language.

A simple but effective hint for beginners is to never stop writing, and if the spellchecker marked a word as an error, the best option is to ignore it, and write the paper up to the end. Only at the end of the text, the spelling errors should be corrected, so the writing workflow remains stable. If during writing down a sentence some word is unknown, then an bilingual “German to English” dictionary is a great help. Other dictionaries like English-to-English, or English-to-german are useless in daily practice. A word by Word translation works surprisingly good, the rest is a question of practice. Writing as much papers and blog posts as possible in English is a good training.

## Peer-review for newbies
A peer-review is quality assessment of a submitted document. In most cases, it is done with the aim to publish a peer-reviewed journal. Most papers in Google Scholar get a peer-review before they get published. This helps to increase the quality and prevent spam.

But how exactly is a good peer-review is done? In a so called Open Peerreview process the interactions between author and reviewer become transparent. That means, everyone can read why a paper gets rejected. Transparency alone is not enough, the more important question is, what are the criteria to judge. A peer-reviewer has two options to select the next paper for a peer-review. The normal way is to chose the next one, that means a paper which was submitted in the last week. This helps to reduce the time, between submission and peer review. The problem with that mode is, that not the peer-reviewer but the author defines the topic. For example, the author submits a paper about Artificial General Intelligence, but the peer-reviewer want's to read a paper about neural networks. In most cases, the mismatch results into a negative peer-review. That means, before the peer-reviewer has read the introduction he knows, that he doesn't like the paper. He will write a polite but negative outlook about the quality of the paper.

The better alternative is to review the papers from a cache. That means, the reviewer has a need, for example he is searching for a paper about neural networks and then he searches the incoming queue of all submitted document for a paper from that domain. In most cases he likes the paper, because it fits perfectly to his own needs as a reader. The peer-review will be more tolerant about the paper. Even low quality paper get a positive outlook.


<a name="projectspast"/></a>
# Projects from the past

## What problems are already solved?
Previous computing researchers have invented the computer itself, programming languages, better hardware and operating systems. From the beginning of 1990s until today a standard setup for a robotics system consists of a microcontroller, a table-sized robotarm, a camera and a workstation in which all components are connected. Every piece of the installation works fine. They are standard-component which are sold by computer manufacturers. Controlling of the robot arm is possible with a joystick and a mouse. The human operator presses buttons, and the robot takes an object.

What is unsolved is everything which goes into the direction of automation. That means, the manual control of the robotarm is the only option the operator has. He has no macro which he can activates, no learning algorithm which can adapt to new situation and it is not possible to program the robot. Sure, the operator can program a sequence of steps, but this would be fixed and is not capable of doing the task robustly again. Manual control the robot arm is economical not practically. It takes longer to pick the object with the robot than doing the same without any computer or robotics.

## Useful programming tools
The following list is not part of robotics itself, but is necessary to realize a working robot-control-system. Most of these techniques are used in normal game-programming and operating system programming too and they are well documented outside of academia:

* Programming languages: C++, Python
* object oriented programming, Multilevel-Inheritance
* IDE: geany, Eclipse
* Physics engine, graphics engine
* pathplanner: navmesh, RRT
* inverse kinematics

__C++ Threads__
```
std::thread thread1;
thread1=std::thread(&classname::methodname, this);
thread1.detach();
---
compile: clang++ -std=c++14 -pthread file.cpp
```

__versioncontrol git__
```
git init (create new project)
git add file.cpp (add file)
git commit -am "TEXT" (Commit)
git tag v0.1 893ffbd8f3 (Tagging)
```

## Robotics competitions
* IEEE Micromouse competition (robot mice in a maze, since late 1970s)
* RoboCup (robotics football, since 1997)
* FIRST LEGO League (beginner robotics challenge, since 1998)
* DARPA Grand Challenge (autonomous driving, since 2004)
* Mario AI Competition (ingame-AI is playing Super Mario, since 2009)
* Student StarCraft AI Tournament (realtime strategy game, since 2011)
* DARPA Robotics Challenge (humanoid robotics, since 2012)
* IBM Watson AI xprize (cognitive computing, since 2016)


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
* AI Scripting
* procedural animation

__AI scripting: Behavior Trees__
```
void task(std::string name) {
  if (name=="init") metaaction("abs",{100,100},{500,100});
  if (name=="pregrasp") metaaction("object",{-50,0},{+50,0});
  if (name=="grasp") metaaction("object",{-20,0},{+20,0});
}
```


__Modelling__
* Object oriented programming
* ontology, "RDF-triple"
* motion primitive, "curriculum learning"
* PDDL domain-modelling
* BDI cognitive architecture

__misc__
* video surveillance
* inverse reinforcement learning
* grounding reinforcement learning


<a name="technical"/></a>
# Technical description
<a name="learningfromdemonstration"/></a>
## Learning from demonstration
The reactive steering paradigm of Craig Reynolds uses a spline for guide wheeled robots. If the robot is outside of the path, he must change the direction to go back to the line. This concept can be generalized to movement over time. A good example is the inverted pendulum problem. The x-axes starts at timecode 0 and ends at timecode 10 seconds. The y-axis consists of the angle of pendulum. The curve in the diagram describes the wanted angle over time. The real pendulum can be on the line or outside the line. With feedback-control it is possible to bring the real angle.in accordance to the wanted angle.

Describing the goal curve can be done with manual demonstration which is generating dots. In the second step the dots are interpolated by a differential equation. This is called linear regressing in machine learning. As a consequence two problems occurring:

1. how to bring the real pendulum to the wanted curve
2. how the shape of the curve looks like

<a name="notes"/></a>
# Short notes
AAAI:
* is a scientific society: Association for the Advancement of Artificial Intelligence
* AI magazine journal: <https://aaai.org/ojs/index.php/aimagazine/issue/archive> Articles from Fall 2016 backwards are provided as OpenAccess

other societies:
* IEEE Robotics and Automation Society (paywall protected papers)
* ACM SIGAI (1000 members)

<a name="bibliography"/></a>
# Annotated Bibliography
## Programming
### Autoit scripting AI
Carvalho, Matheus C. Practical Laboratory Automation: Made Easy with AutoIt. John Wiley & Sons, 2017.

Autoit is a macro language which runs under MS-Windows. It is very common outside of Academia in the Aimbot-community. That are people who are authoring scripted Artificial Intelligence which can play Flash-games or Windows-games. The aimbot-community is using an existing game, and programs on top a bot, who plays the game autonomously.

### Box2D Tutorial
<http://www.iforce2d.net/b2dtut/>

In programming examples for C++ the Box2D physics engine is explained. Many graphical examples are given, of how to place joints and use boxed for creating physics-based games.

### OpenAI gym toolbox for reinforcement learning
Brockman, G., Cheung, V., Pettersson, L., Schneider, J., Schulman, J., Tang, J., & Zaremba, W. (2016). OpenAI gym. arXiv preprint arXiv:1606.01540.

OpenAI is a programming environment for creating a motion controller which plays games like Breakout and Pong. It is implemented in the Python programming language and is attractive to mainstream programmers. In most cases, reinforcement learning together with neural networks is used for solving the games.


### Q-Learning
http://mnemstudio.org/path-finding-q-learning-tutorial.htm

Step by step tutorial for implementing a q-learning algorithm. A q-table is explained and the learning step for updating the values.

### RRT programming
<http://msl.cs.illinois.edu/~lavalle/sub/rrt.py>

Contains sourcecode in Python for programming the RRT (rapidly exploring random trees) algorithm. The example is very short and shows how to select the next node in the graph. It is done from outside, that means a random point in the area of 640x480 pixel is selected and for that point the nearest node in the RRT-graph is determined.


## Philosophy
### BEAM robotics
Hasslacher, Brosl, and Mark W. Tilden. "Living machines." Robotics and autonomous systems 15.1-2 (1995): 143-169.

BEAM robotics is an anti-pattern to normal robotics programming. Instead of creating algorithm, analog hardware is used. The nv-neuron controls self-made biped walkers which are often equipped with solarpanels. The concept is similar to the early braitenberg-vehicles and has created since the year 2000 a maker-movement, called BEAM community.

### Limitations of artificial intelligence
Dreyfus, Hubert L. "Alchemy and artificial intelligence." (1965).

Heßler, Martina. "Die Halle 54 bei Volkswagen und die Grenzen der Automatisierung." Zeithistorische Forschungen 11 (2014): 56-76.

German paper about problems in overengineering in "Hall 54" at VW. They have equipped in the 1980s the production line with robots and the result was a loss in productivity and frustration for the human workers. So the idea of VW was, that the robots are wrong and they decided to stop all automation projects. Today, human workers assembly the cars manual in the Transparent Factory.

## Natural language ontology
### Multimodal planning
Barry, Jennifer Lynn. Manipulation with diverse actions. Diss. Massachusetts Institute of Technology, 2013.

RRT is used together with motion primitive for sampling the action-space.

### Language guided planning
Kaplan, Russell, Christopher Sauer, and Alexander Sosa. "Beating atari with natural language guided reinforcement learning." arXiv preprint arXiv:1704.05539 (2017).

Domain knowledge about the Atari game "Montezuma’s Revenge" is encoded in natural language primitive and is executed by a DQN neural network.

### Poeticon++
Yang, Y., Guha, A., Fermüller, C., & Aloimonos, Y. (2014, November). Manipulation action tree bank: A knowledge resource for humanoids. In Humanoid Robots (Humanoids), 2014 14th IEEE-RAS International Conference on (pp. 987-992). IEEE. ----- Yiannis Aloimonos, <https://scholar.google.com/citations?user=7QmEsOwAAAAJ&hl=en&oi=sra>

## Computeranimation
### Jack virtual human
Phillips, C. B., & Badler, N. I. (1991). Interactive behaviors for bipedal articulated figures (Vol. 25, No. 4, pp. 359-362). ACM. --- (Norman Badler, <https://scholar.google.com/citations?user=e8e5qGcAAAAJ&hl=en&oi=ao>)

### Twig, an open-source procedural character animation system
Horswill, I. D. (2009). Lightweight procedural animation with believable physical interactions. IEEE Transactions on Computational Intelligence and AI in Games, 1(1), 39-49. ------ Ian Douglas Horswill, <https://scholar.google.com/citations?user=YZesz7sAAAAJ&hl=en&oi=sra>

### SIMBICON finite state machine for walking
Yin, K., Loken, K., & Van de Panne, M. (2007, August). Simbicon: Simple biped locomotion control. In ACM Transactions on Graphics (TOG) (Vol. 26, No. 3, p. 105). ACM. ------ Michiel van de Panne, <https://scholar.google.com/citations?user=lJwPbcUAAAAJ&hl=en&oi=ao>

Simbicon was a project in computeranimation for a biped character. It uses handcrafted Finite-state-machines which were developed as domain-knowledge. At least in the simulator, it works great.

### Keyframe vs trajectory based teaching
Akgun, Baris, et al. "Keyframe-based learning from demonstration." International Journal of Social Robotics 4.4 (2012): 343-355.

### Keyframe + motion primitive
Clegg, Alexander, et al. "Animating human dressing." ACM Transactions on Graphics (TOG) 34.4 (2015): 116.

The papers shows motion primitive plus keyframes for animating a cloth-dressing workflow

## Interactive control
### Human-in-the-loop
Olson, Edwin, et al. "Progress toward multi‐robot reconnaissance and the MAGIC 2010 competition." Journal of Field Robotics 29.5 (2012): 762-792.

Instead of programming autonomous robots, the human-operator is put into the control loop. This results into a semi-autonomous system. The human-operator observes the scenario and gives high-level-goals, while the robots are doing lowlevel tasks. The further aim is to reduce the workload for the human-operator, so that he can control a robotics swarm with an interface comparable to a realtime-strategy game.

### Steering
Reynolds, Craig W. "Steering behaviors for autonomous characters." Game developers conference. Vol. 1999. 1999.

Steering is a simple form of tracking control, which is based on path-following. It works with a feedback loop, that means the current position is compared to the goal position and a reactive movement is executed in realtime.

## Learning from Demonstration
### Introduction
Bentivegna, D. C., and Christopher G. Atkeson. "Using primitives in learning from observation." First IEEE-RAS International Conference on Humanoid Robots (Humanoids 2000). 2000.

### Inverse Reinforcement Learning
Atkeson, C. G., & Schaal, S. (1997, July). Robot learning from demonstration. In ICML (Vol. 97, pp. 12-20).

### DMP
(Stefan Schaal, <https://scholar.google.com/citations?user=YGQs1AYAAAAJ&hl=en&oi=ao>)

### Table tennis with robotarm
Englert, Peter, et al. "Model-based imitation learning by probabilistic trajectory matching." Robotics and Automation (ICRA), 2013 IEEE International Conference on. IEEE, 2013.

Explains the Learning from demonstration idea on the example of table tennis with a real robot arm. In a diagram, the shape of the expert demonstration is shown together with the automatic controller which is working with a neural network.

## Case-based reasoning
### Learning from Demonstration
Atkeson, Christopher G., and Stefan Schaal. "Learning tasks from a single demonstration." Robotics and Automation, 1997. Proceedings., 1997 IEEE International Conference on. Vol. 2. IEEE, 1997.

Most important paper about “Learning from demonstration”. It describes the general idea on the pendulum swing up task. The feature which is recorded from the human demonstration is the angle. The tracking controller is trying to follow the recording in the replay.

### Discrete case-based planning
Ontanón, Santiago, et al. "Learning from human demonstrations for real-time case-based planning." (2009).

The case-based planner “Darmok 2 (D2)” implements a learning-from-demonstration strategy on a symbolic level. He analyses existing gamelogs and create case-library.

### Continuous case-based reasoning
Ram, Ashwin, and Juan Carlos Santamaria. "Continuous case-based reasoning." Artificial Intelligence 90.1-2 (1997): 25-77.

page 14: sensory input and motion commands are recorded over time and stored in a case-based reasoning system


## Behavior Trees
### ROS
Bollini, Mario, et al. "Interpreting and executing recipes with a cooking robot." Experimental Robotics. Springer, Heidelberg, 2013.

Describes the PR2 baking robot, which uses a recipe library for compiling actions. It is comparable to the Knowrob pipeline, in which knowledge is stored with natural language ontologies.

## Neural Network
### Neural Turing Machine
OLIVEIRA JUNIOR, Wilson Rosa de. "Turing's analysis of computation and artificial neural network." (2004).

Phd Thesis about the history of neural turing machines. The external turing machine is explained, which is equal to the implementation of Deep Mind. A neural network stores the output onto a tape, and get access to the tape later. In the paper also a history of the neural turing machine is given. It seems that McCulloch has had the same idea in past.

Greve, Rasmus Boll, Emil Juul Jacobsen, and Sebastian Risi. "Evolving neural turing machines for reward-based learning." Proceedings of the Genetic and Evolutionary Computation Conference 2016. ACM, 2016.

The figure on page 3 shows a combination between a artificial neural network which is evolved with the NEAT algorithm and a turing-machine. The neural network is the main program which controls the system. It uses the memory of the turing-machine as an external memory.

### Forward simulation with a Neural Network
Grzeszczuk, Radek, Demetri Terzopoulos, and Geoffrey Hinton. "Neuroanimator: Fast neural network emulation and control of physics-based models." Proceedings of the 25th annual conference on Computer graphics and interactive techniques. ACM, 1998.

Instead of using a physics engine to predict future system states, a trained neural network is used which speeds up the performance. A second advantage is, that neural networks are analytically differentiable which makes it easy to compute optimal controllers. Hints from the paper are:
- use many small networks instead of one big networks (one for torso, one for the arm and one for the leg)
- learning of changes instead of absolute positions

## Misc
n.n.


## Not wanted literature
### Proof of Learning from demonstration
Neu, Gergely, and Csaba Szepesvári. "Apprenticeship learning using inverse reinforcement learning and gradient methods." arXiv preprint arXiv:1206.5264 (2012).

The above cited paper is devoted to prove a mathematical system. Instead of asking for practical usage in a robotics competition, the idea is to confuse the reader with mathematical formulas. From a standpoint of computerscience, the used equations are trivial. They are simple sum-signs and gradients to differential equations. From a perspective of explaining the subject it would make sense to replace the formulas with normal Python sourcecode and demonstrate, that even non-mathematician will understand it.

### Learning from demonstration
Brys, Tim, et al. "Reinforcement Learning from Demonstration through Shaping." IJCAI. 2015.

In the domain of “Mario AI” a Learning from demonstration algorithm is presented. The sourcecode is missing, the paper contains too much equations and is hard to understand. The idea in general “inverse reinforcement learning” is right and powerful but the implementation is not reproducible.

### Teleoperation
Omarali, Bukeikhan, et al. "Real-Time Predictive Control of an UR5 Robotic Arm Through Human Upper Limb Motion Tracking." Proceedings of the Companion of the 2017 ACM/IEEE International Conference on Human-Robot Interaction. ACM, 2017.

Short, and boring paper about the combination between teleoperation and model predictive control. The human-operator sets with his movement abstract goals, which are fulfilled by the motion controller in the robot system. The controller itself is a pid-controller that means it is not real model-predictive-control but only a tracking of a spline-curve. If the movements are more complex and go through obstacle the system will fail.

## Weblinks
* Markdown online editor, <https://jbt.github.io/markdown-editor/>
* Markdown toc table-of-contents generator, <https://ecotrust-canada.github.io/markdown-toc/>
* Openwetware "lab wiki", <https://openwetware.org/wiki/Main_Page>
* Scholarpedia, <http://www.scholarpedia.org>
* Annotated bibliography in computersciences, <https://en.wikipedia.org/wiki/List_of_important_publications_in_computer_science>

