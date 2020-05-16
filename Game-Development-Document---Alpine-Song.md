# Game Overview

##### Table of Contents  (I'm working on it)
[Headers](#headers)  
[Emphasis](#emphasis)  
...snip...    
<a name="headers"/>
## Headers

## Game Concept
You are a milk maid in the high mountains of Central Europe. You need to bring your 2 cows, as well as the cows of your neighbors from the high summer pastures to the winter pastures in the lowland. Along the way you get your cows around obstetrical, keep them from constantly being distractions, and stop them from spooking every time they see a goose. At your disposal are a cattle dog, a stick, some rope, and your alluring voice. 

## Genre
Alpine Song is a simple mobile, puzzle game. Use logic and your limited tools to accomplish simple tasks that may be more complex than they appear.

### Target Audience
Children - ages 8-14, Women - ages 24-50, people who like cute and calming games. 
Similar target audience as Fe, Untitled Goose Game, and That Game Company.

### Game Flow Summary

### Login Screen

### Look and Feel

### Style

### Reference Art

## Vocabulary

## Naming Conventions

### Art

### Programming

# Gameplay and Mechanics

## Gameplay

### Game Progression

### Challenge Structure

### Puzzle Structure

### Objectives

### Play Flow

#### Day 1 - task 1 (mechanics necessary for Vertical Slice in this section)
Milk Maid (MM) wakes up and exits her house and goes out into her garden. (Morning wake up music is playing.) There is one cow in the pasture by the house, but your other cow has wandered out through the open gate (this is a frequent occurrence). You have to go find the cow.

You go through the open pasture gate (more active music starts playing) and out to a hilly vista - a sloping grass hill that leads down to a lake with sparse trees. Your other cow is down there.

You call to it. The cow notices your call, but goes back to what its doing. You have to call several times to convince it that you mean business. Eventually the cow starts to trot over, but it has to go past the lake. 

There are geese at the lake. You do not currently have anything to deal with the geese, other than to shoo them away. (Geese get angry when you do this and chase you). You eventually figure out that you can call your cow to go around the geese. You take the cow back up to your pasture.

#### Day 1 - task 2
Up in your garden (which is all fallow at this point in the season) you hear 2 different people calling you from 2 different directions. You only have the time to visit one of the callers that day.

## Mechanics

### Physics 

### [Movement](https://github.com/In-Good-Company/Alpine-Song/wiki/Movement) 

### [Objects](https://github.com/In-Good-Company/Alpine-Song/wiki/Objectives) 

### [Actions](https://github.com/In-Good-Company/Alpine-Song/wiki/Actions) 

### [Combat](https://github.com/In-Good-Company/Alpine-Song/wiki/Combat) 

### [Economy](https://github.com/In-Good-Company/Alpine-Song/wiki/Economy) 

### [Screen Flow](https://github.com/In-Good-Company/Alpine-Song/wiki/Screen_Flow) 

### [Game Options](https://github.com/In-Good-Company/Alpine-Song/wiki/Game_Options) 

### [Replaying and Saving - if any](https://github.com/In-Good-Company/Alpine-Song/wiki/Replaying_and_Saving) 

### [Cheats and Easter Eggs](https://github.com/In-Good-Company/Alpine-Song/wiki/Cheats_and_Easter_Eggs) 

### [Interface](https://github.com/In-Good-Company/Alpine-Song/wiki/Interface) 

### [Visual System](https://github.com/In-Good-Company/Alpine-Song/wiki/Visual_System) 

### [Operation of Interactive Objects](https://github.com/In-Good-Company/Alpine-Song/wiki/Interactive_Objects)

### [Physical Touch](https://github.com/In-Good-Company/Alpine-Song/wiki/Physical_Touch) 

### [Control Systems](https://github.com/In-Good-Company/Alpine-Song/wiki/Control_System) 

# [Story, Setting, and Character](https://github.com/In-Good-Company/Alpine-Song/wiki/Story_Setting_Character) 

### [Setting](https://github.com/In-Good-Company/Alpine-Song/wiki/Setting) 

### [Game World](https://github.com/In-Good-Company/Alpine-Song/wiki/Game_World) 

### [Characters](https://github.com/In-Good-Company/Alpine-Song/wiki/Characters) 

# [Technical](https://github.com/In-Good-Company/Alpine-Song/wiki/Technical) 

(excerpt from Alex, to be edited)
Ok so I've come up with a better plan for the merging situation. There's simply too much data for the scene to merge together. However, prefab, data, scripts, wwise shit is easily transferable into other scenes. Working in separate branches can work the exact same as always. However the difference is that what will be imported into master will only be the prefabs that we put together to then be hooked up into the master once their in. Not a big deal since I doubt there gana be a whole hell of alot of things that directly mess with scene data. This does mean though documentation in github and in the code is gana be a big priority to those who need to integrate stuff into the master drive. This also means that we will be using the master as a staging area for all the stuff and since we can test stuff with stashes before integration, pull requests are going to be a bigger factor in our pipeline. About once a month or so I plan on rebasing the project, which means it clears the history and keeps everything clean. Let me know if yall have questions

### [Target Hardware](https://github.com/In-Good-Company/Alpine-Song/wiki/Target_Hardward) 

## [Development](https://github.com/In-Good-Company/Alpine-Song/wiki/Development) 

### [Hardware](https://github.com/In-Good-Company/Alpine-Song/wiki/Hardware) 

### [Software](https://github.com/In-Good-Company/Alpine-Song/wiki/Software) 

### [Network Requirements](https://github.com/In-Good-Company/Alpine-Song/wiki/Network_Requirements) 

# [Production](https://github.com/In-Good-Company/Alpine-Song/wiki/Production) 

## [Timeline](https://github.com/In-Good-Company/Alpine-Song/wiki/Timeline) 

### [Pre-Production](https://github.com/In-Good-Company/Alpine-Song/wiki/Pre-Production) 

### [Vertical Slice](https://github.com/In-Good-Company/Alpine-Song/wiki/Vertical_Slice) 

### [Tutorial](https://github.com/In-Good-Company/Alpine-Song/wiki/Tutorial) 

### [Prototype](https://github.com/In-Good-Company/Alpine-Song/wiki/Prototype) 

## Team
### Management

Team Lead - Alexander Dauenhauer
ajdauen@gmail.com

Production/Admin - Theyah Moon
alethearia@gmail.com

### Art

Art Coordinator - Theyah Moon

Conceptual Artist - Kelli Wilson
nytmarecreations@hotmail.com

3D Artist - Kelli Wilson

3D Animator - Theyah Moon

### Engine and Programming

Engineer - Alexander Dauenhauer

Programmer - Damon Smith
damonpw@gmail.com

Programmer - Dasha Moyer
dashamoyer@gmail.com

### Sound

Sound Design - DC
danialcopeland@gmail.com

Original Sound Track - Henry Frigon
Frigon.henry@gmail.com

### Production Tools 
* Repository - GitHub
* Documentation - Wiki
* Project Assignments - Kanban - GitHub Projects
* Bug Tracking - GitHub Projects

### Agile Work Flow
#### Requirements
* Determine the required workload
* Determine the due dates
* Break down work load by Milestones
* Break down Milestones into weekly tasks
#### Development
* Assign weekly tasks - break them down into smaller sub-tasks if necessary
* Work Programming as the primary driving force with concept providing motivation
* Add art as it comes out

An engineer builds and adds new components, functions, and mechanics to the project

A dedicated Bug-Fixer works closely with the Engineer to fix any bugs as they come up in Testing.

A secondary developer takes on functions, components, and mechanics. 

#### Testing
* Once a week the project is compiled and tested by the crew
#### Feedback
* After testing, the team takes extensive notes
* Notes are compiled into tasks and are incorporated into the following week's tasks
#### Delivery
* At the end of each milestone a delivery will be compiled and built
* Milestones listed above
#### Further Development and Feedback
There will be a 3 week turnaround between final deliveries and feedback on bugs and issues before moving on to the next milestone