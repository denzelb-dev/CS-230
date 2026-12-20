# CS 230 Operating Platforms Portfolio

**Denzel Brown**

This repository contains my completed software design document for The Gaming Room and my reflection on the design process.

## Project Artifact

[Completed Software Design Document](Denzel_Brown_CS230_Project_Three.docx)

The document includes the client requirements, design constraints, domain model, operating platform evaluation, and recommendations for architecture, storage, memory, networking, and security.

## Client and Software Requirements

The Gaming Room was the client for this project. The company wanted to expand its Android game, Draw It or Lose It, into a web-based application that players could access from different operating platforms. The game needed to support multiple games, teams, and players while maintaining unique names and identifiers. It also needed consistent round timing and a drawing that becomes fully visible after 30 seconds. My design proposed a shared Java server and a responsive browser interface so desktop and mobile users could access the same service.

## What I Did Particularly Well

I think I did well connecting the client's requirements to specific design decisions. Instead of only listing operating systems, I compared their hosting options, costs, development tools, and client compatibility. I also explained why Linux was a suitable server choice and connected that recommendation to storage, memory, security, and growth. The UML discussion helped me communicate how the classes relate and how the singleton and iterator patterns support the prototype.

## How the Design Document Helped With Development

Working through the document helped me organize the requirements before making changes to the code. The domain model showed which classes shared identity behavior and which classes owned teams and players. That made it easier to understand where inheritance and common methods belonged. Writing down the constraints also helped me recognize the difference between a working Java prototype and a deployed application that must handle concurrent users, network interruptions, and persistent data.

## What I Would Revise

I would improve the platform evaluation by adding measured performance results. The document discusses scalability and testing, but benchmarks would provide stronger evidence for the recommendations. I would test concurrent games, image-loading times, memory usage, and reconnection behavior on different devices. I would then use those results to refine cache sizes, server capacity, and estimated operating costs.

## Interpreting and Addressing User Needs

I translated the client's needs into requirements for access, gameplay, and reliability. Supporting multiple platforms led me toward a browser interface, while timed rounds required the server to control deadlines. Unique names required coordinated validation, and multiple server instances would require database constraints instead of relying only on a singleton. Considering user needs matters because a design can be technically functional while still being difficult to use or failing to provide a fair game. Players need a consistent experience regardless of their device or connection.

## My Design Approach and Future Strategies

I approached the project by identifying requirements, reviewing the UML, comparing platforms, and selecting technologies that fit the client's needs. I then considered how the components would work together and what could happen when a server or network connection failed. For future projects, I would use requirements checklists, UML diagrams, small prototypes, and early performance testing. I would also review security throughout development and ask users for feedback before committing to major design choices.
