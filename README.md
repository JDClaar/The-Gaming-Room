# Draw It or Lose It: Software Design Document

- **Author:** Jesse Claar
- **Course:** CS 230, Operating Platforms
- **Deliverable:** [Software Design Document (.docx)](./CS%20230%20Project%20Software%20Document%20Project%203.docx)

## Project Summary

The client was **The Gaming Room**, which offers *Draw It or Lose It*, a team-based guessing game where stock drawings are revealed over time and teams race to name the picture. The game existed only as an Android app. The client wanted a **web-based version that works across multiple platforms**, and its staff were new to web development environments.

As the consulting team (Creative Technology Solutions), I produced a software design document covering the requirements, design constraints, a UML domain model, an evaluation of Mac, Linux, Windows and mobile platforms, and a recommendation for the server platform. The design is an object-oriented Java application in which `Game`, `Team` and `Player` extend a shared `Entity` base class. A `GameService` class uses the **singleton pattern** so only one instance exists in memory, and the **iterator pattern** to check for existing names before creating anything, which keeps names unique. I recommended **Windows Server** as the host, with a browser-based client so every platform reaches the same game server.

## What did I do particularly well?

I think the strongest parts are the Design Constraints and Recommendations sections. Each constraint (latency, multiple platforms, concurrent users, in-memory state, security, staff skills) is paired with a concrete implication for the design, so the client sees why a limit matters and what it changes. For example, the document explains that the server must own the game state and round timers so that a slow connection cannot change the outcome.

I also tried to be honest about trade-offs. The Evaluation table gives licensing costs, team impact and a bottom line for every platform, and the recommendation acknowledges that Linux is cheaper and stays available later as a deployment change. The Executive Summary states what the prototype does not do yet (persistence, drawing library, timers, UI, accounts), so the client is not surprised later.

## How did working through the design document help when developing the code?

Deciding on the class structure first made the code much simpler to write. Because the document already settled that `Entity` holds the `id` and `name`, that `GameService` is a singleton, and that every add method searches before creating, the implementation was mostly a matter of following the plan. Writing out the pattern choices also forced me to ask what could go wrong, such as two threads asking for the first `GameService` at the same time (handled with a synchronized `getInstance`) or the identifier counters handing out the same value twice. The document's list of what the prototype does not cover also gives me a clear to-do list for the next stage.

## If I could revise one part, what would it be?

I would revise the **System Architecture View**. That section is still the template placeholder, and the Recommendations discuss the client-server design, WebSockets, load balancing and database in prose only. I would add a logical topology diagram showing browsers and apps, the load balancer, the game servers, the database and the drawing library or CDN. I would also add a sequence diagram for "create a game and join a team" so the runtime behavior is visible alongside the class diagram. That would make it easier for the client and developers to see how the pieces fit together, and where the single `GameService` becomes a bottleneck as traffic grows.

## How did I interpret the user's needs and build them into the design?

I started from what the client actually said and turned each statement into something testable:

- "A game has one or more teams, and each team has multiple players" became the one-to-many composition from `Game` to `Team` to `Player`.
- "Users must be able to check whether a name is in use" and the unique-name requirement became the iterator-based search that returns the existing item instead of creating a duplicate.
- "Only one game service in memory" became the singleton.
- "Multiple platforms" and "staff new to web environments" drove the choice of a single Java codebase with a responsive browser client, and a platform that is easy for the staff to learn.

I also tried to include needs the client did not state but will care about, such as security of young players' information and data that must survive a restart. Where I made an assumption (names unique per game for teams and per team for players), I flagged it in the Executive Summary so the client can confirm it. Considering the user's needs matters because a design can be technically correct and still fail if it solves the wrong problem. Mistakes in understanding needs are cheap to fix on paper and expensive to fix after code is written.

## How did I approach designing the software?

I worked from the outside in: client request, requirements, constraints, domain model, design patterns, then the platform and infrastructure evaluation. Each step narrowed the choices for the next one. Keeping software decisions ahead of hardware decisions, as the client asked, let me recommend a platform based on what the application needs.

For a similar project in the future I would keep this structure and add a few techniques:

- **User stories and use cases** to capture requirements from the player's and staff's point of view.
- **Sequence and activity diagrams** to show behavior over time, not only structure.
- **Early client check-ins** to confirm assumptions, such as the name-uniqueness rules, before building on them.
- **Small prototypes of risky areas**, like timer handling and image streaming, before committing to the design.
- **Design reviews** with teammates to catch gaps I cannot see myself.
