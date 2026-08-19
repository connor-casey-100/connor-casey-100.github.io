---
layout: default
title: Connor Casey ePortfolio
---

## Professional Self-Assessment

Throughout my computer science degree program and the development of this ePortfolio, I have developed a solid foundation across software design, system architectures, and defensive programming. My coursework has shown me the importance of writing clean, maintainable code while ensuring good security, scalability, and user experience. As a software developer, my goal is to build reliable solutions that solve real-world problems. Developing this portfolio has allowed me to reflect on my growth, refine my technical skills, and showcase my readiness to enter the computer science job market.

My academic journey has provided extensive hands-on experience across multiple core areas of computer science:

* **Collaborating in a Team Environment & Communicating with Stakeholders:** In courses like *CS 250: Software Development Lifecycle* and *IT 315: Object-Oriented Analysis and Design*, I learned how to translate broad client requirements into actionable user stories, design specifications, and UML diagrams. Learning how to work within iterative Agile frameworks helped me understand the importance of clear communication between developers and non-technical stakeholders, ensuring project milestones align with business objectives.
* **Software Engineering & Quality Assurance:** In *CS 320: Software Test, Automation QA*, I focused on automated testing, code coverage, and unit test suites to prevent bugs and validate edge cases before deployment. In *CS 350: Emerging Systems Architectures and Technologies*, I expanded into intelligent systems, utilizing Deep Q-Learning to train a neural network to navigate an environment and locate a target on a grid in the most efficient way possible. 
* **Data Structures & Algorithms:** Through *CS 300: DSA: Analysis and Design*, I developed an understanding of algorithmic efficiency and Big-O analysis. I learned to evaluate trade-offs between memory overhead and execution speed, applying structures like hash maps, binary trees, and sorting algorithms to handle data efficiently.
* **Databases & Data Persistence:** In a SQL course at a previous university and *CS 340: Client/Server Development*, I gained experience designing relational database schemas, writing SQL queries, and utilizing NoSQL database solutions for document storage. This coursework highlighted the importance of relational constraints, index optimization, and the Data Access Object (DAO) pattern to separate application logic from persistence layers.
* **Security Mindset:** In *CS 305: Software Security*, I learned to evaluate software for vulnerabilities and build security into every stage of development. This included sanitizing inputs to prevent injection attacks, implementing cryptographic hashing with randomized salts to secure stored credentials, and ensuring sensitive data is protected both in transit and at rest.

---

The centerpiece of this ePortfolio is an enhanced Android Inventory Tracking Application, originally developed in *CS 360: Mobile Architecture and Programming*. While it began as a simple mobile application with local SQLite storage and automated SMS out-of-stock alerts, I selected it for enhancement across three distinct technical categories to showcase the full range of my abilities:

1. **Software Engineering and Design:** I refactored the application’s architecture to align with Model-View-Controller (MVC) and Material Design 3 guidelines. This separated UI views from business logic and controllers and integrated Material Design 3 components.
2. **Algorithms and Data Structures:** I eliminated performance-heavy disk reads by implementing an in-memory `InventoryCache` utilizing a HashMap for O(1) constant-time search lookups. Additionally, I built an `InventorySorter` class featuring a custom QuickSort algorithm O(*n* log *n*) average time complexity, allowing users to sort inventory items by quantity or name.
3. **Databases and Security:** I transitioned the database architecture from basic plaintext credential storage into a cryptographic authentication system. Using SHA-256 hashing and unique 16-byte salts generated via `SecureRandom`, passwords are secure against unauthorized exposure. I also separated database operations into dedicated DAOs (`UserDao` and `InventoryDao`).

---

## Code Review
* **Walkthrough Video:** [Code Review Video Link (YouTube)](https://youtu.be/a_NU3K-Hs3k)

---

## Course Artifacts
Explore the original and enhanced Inventory Tracking Android Application:

* **Original Artifact:** [Download Original Project (.zip)](./artifacts/InventoryTrackingOriginalConnorC.zip)
* **Enhanced Artifact:** [Download Enhanced Project (.zip)](./artifacts/InventoryTrackingImprovedConnorC.zip)

---

## Artifact Enhancement Narratives

### Enhancement 1: Software Design and Engineering
* **Overview** Refactored the application to an MVC architecture while upgrading the UI to Material Design 3 standards. Separated the business logic from UI rendering.
* **Full Narrative:** [Read Enhancement One Narrative (PDF)](./narratives/Enhancement%20One%20Narrative%20Connor%20Casey.pdf)

### Enhancement 2: Data Structures and Algorithms
* **Overview** Implemented an in-memory `InventoryCache` using a HashMap to enable O(1) constant-time search queries on the main dashboard. Added an `InventorySorter` with an O(*n* log *n*) QuickSort algorithm to reorder inventory by quantity or name.
* **Full Narrative:** [Read Enhancement Two Narrative (PDF)](./narratives/Enhancement%20Two%20Narrative%20Connor%20Casey.pdf)

### Enhancement 3: Databases
* **Overview** Transitioned from a plaintext credential storage to a secure authentication system using salted SHA-256 cryptographic hashing. Separated database operations in DAO classes.
* **Full Narrative:** [Read Enhancement Three Narrative (PDF)](./narratives/Enhancement%20Three%20Narrative%20Connor%20Casey.pdf)