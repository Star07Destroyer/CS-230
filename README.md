# CS 230 Operating Platforms – Draw It or Lose It Software Design

This repository contains the software design document I completed for The Gaming Room in CS 230 at SNHU.

## Briefly summarize The Gaming Room client and their software requirements.

The Gaming Room is a client that had a game called Draw It or Lose It that only ran on Android. The game is similar to Win, Lose or Draw, where teams guess a puzzle while the app renders stock drawings as clues over four timed rounds. They wanted to turn it into a web-based game that could run on multiple platforms. Their requirements were that a game can have one or more teams, each team can have multiple players, game and team names have to be unique, and only one instance of the game service can exist in memory at a time.

## What did you do particularly well in developing this documentation?

I think I did best at connecting the document to the actual code. The domain model section explains the Entity base class, inheritance, and the singleton and iterator patterns the same way they are used in the Java application, so the design and the code match. The evaluation also gives the client real numbers like licensing costs and app store fees instead of just general pros and cons, which makes it easier for them to make a decision.

## What about the process of working through a design document did you find helpful when developing the code?

Writing out the requirements and design constraints first made the code a lot more straightforward. Once I had already worked out that names had to be unique and only one GameService could exist, I knew going in that I needed the singleton pattern and an iterator to check names before adding anything. The UML diagram also showed exactly how Game, Team and Player should inherit from Entity, so I wasn't guessing at the structure while coding.

## If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?

I would revise the design constraints to deal with concurrency and multiple servers from the start. My instructor pointed out that the singleton only guarantees one GameService per server, so if the game runs on several servers the unique IDs and names would need to come from a shared database. I added this to the recommendations later, but I would put it in the earlier sections too and make the id counters thread safe in the code.

## How did you interpret the user's needs and implement them into your software design? Why is it so important to consider the user's needs when designing?

I took each of the client's requirements and turned it into something specific in the design. Multiple teams and players became the one-to-many relationships between Game, Team and Player, unique names became the iterator checks in addGame, addTeam and addPlayer, and the need to run on multiple platforms led to a web-based client and a Linux server that every device can reach. Considering the user's needs is important because a technically good design is still a failure if it doesn't solve the problem the client actually has, and it is much cheaper to get it right in the design than to change it after the code is written.

## How did you approach designing software? What techniques or strategies would you use in the future to analyze and design a similar software application?

I started from the requirements, then worked out the constraints, then built the class structure with UML before writing code, and finally evaluated the platforms to make a recommendation. In the future I would keep using that same order and keep using UML diagrams and known design patterns like singleton and iterator where they fit. I would also plan for scaling, security and concurrency earlier instead of treating them as later steps, and I would build small prototypes, like the REST authentication app from Module Four, to test ideas before committing to them.

---

*AI use: I used Claude (Anthropic) to help draft and format parts of the software design document and this README. The design decisions and final content were reviewed by me.*
