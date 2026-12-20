# CS 230 Project Software Design
 
This repository contains the software design document I created for The Gaming Room as part of CS 230 Operating Platforms.
 
## The Client and Their Requirements
 
The Gaming Room is a company that makes and sells games. They had a game called Draw It or Lose It that was only available on Android, and they wanted to expand it into a web-based application that could be played on multiple platforms. The game needed to support multiple teams with multiple players, unique game and team names, and only one instance of the game service in memory at a time.
 
## What I Did Well
 
I think I did a good job of tying everything back to the client's requirements. The evaluation of the different operating platforms and the final recommendations both focused on what The Gaming Room actually needed rather than just listing pros and cons.
 
## How the Design Document Helped With the Code
 
Working through the UML diagram and design constraints first made the code much easier to write. Things like the singleton GameService and the Entity base class were already planned out, so when it came time to write the code, I pretty much already knew how everything fit together.
 
## What I Would Revise
 
I would revise the System Architecture View section. It wasn't required for this project, so it was left empty, but I think adding a diagram showing how the clients, server, database, and image storage all connect would make the document a lot easier to understand.
 
## Interpreting the User's Needs
 
The main user need was being able to play the game on any device, which is why I recommended a web-based application that runs in a browser. I also considered things like having images ready before each round so the game runs smoothly. Considering the user's needs is important because ultimately, the users are the ones who decide if the software is successful.
 
## My Approach to Designing Software
 
I started with the requirements and constraints, then built out the domain model, and then evaluated the platforms before making recommendations. In the future, I would use the same approach, but I would also try to create a simple prototype earlier on to test ideas before committing to a design.
