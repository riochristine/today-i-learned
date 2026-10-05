# Application Development Concepts

**Date learned:** October 3, 2026 

**Learning platform or course:** COMP 019 - Applications Development and Emerging Technologies

## What I learned

- Learned that application development involves the entire process of creating and maintaining software, not only writing code.
- Compared common software development approaches, architectures, and patterns.
- Reviewed how modern development connects planning, collaboration, automation, deployment, and maintenance.

### Application development

#### Scope and purpose

- Application development is the process of creating software that performs tasks or solves real-world problems.
- Writing code is only one part of the process. Development also includes planning, design, testing, deployment, and maintenance.
- A successful application should address user or business requirements instead of focusing only on technical implementation.

### Software Development Life Cycle

#### Purpose of the SDLC

- The Software Development Life Cycle, or SDLC, provides a structured process for designing, developing, releasing, and maintaining software.
- It helps development teams organize their responsibilities and coordinate their work.
- Following an SDLC can help manage project risks, costs, requirements, and software quality, although it does not guarantee that problems will be avoided.

#### Core phases

1. **Planning and requirements:** Identify the problem, business needs, users, and expected system behavior.
2. **Design:** Plan the system architecture, database structure, interface, and other technical components.
3. **Implementation:** Translate the design into executable code, such as C# code.
4. **Testing:** Check whether the application meets its requirements and identify defects.
5. **Deployment:** Release the application to its intended users or environment.
6. **Maintenance:** Fix post-release problems, improve the application, and add necessary features.

- The exact names, boundaries, and order of these phases can vary between organizations and development methodologies.

### Development models

#### Waterfall model

- Waterfall organizes development into sequential phases that generally move from requirements to maintenance.
- A phase is normally completed and reviewed before the project moves to the next major phase.
- Its structured milestones and documentation can make progress easier to track.
- Late requirement changes can be difficult or expensive because they may require previous designs and completed work to be revised.
- Real Waterfall projects may allow some feedback between phases, so the model is not always completely one-directional.

#### Agile development

- Agile development uses shorter iterations and frequent feedback instead of treating the project as one fixed sequence.
- Teams deliver and evaluate smaller increments of the software throughout development.
- Agile values:
  - Individuals and interactions over processes and tools
  - Working software over comprehensive documentation
  - Customer collaboration over contract negotiation
  - Responding to change over following a plan
- The values do not mean that processes, tools, documentation, contracts, or plans are unimportant. They mean the items on the left are valued more.
- Agile approaches can make changing requirements easier to address, but teams still need planning, communication, and technical discipline.

### Scrum framework

#### Sprints

- A Sprint is a fixed-length development cycle in Scrum.
- A Sprint lasts one month or less, with many teams choosing shorter durations such as two weeks.
- Each Sprint is intended to produce a usable Increment that moves the product toward its Product Goal.
- A Sprint does not necessarily release a complete feature directly to users.

#### Scrum accountabilities

- The **Product Owner** is accountable for maximizing product value and managing the Product Backlog.
- The **Scrum Master** helps the team understand and apply Scrum and supports the removal of impediments.
- The **Developers** create a usable Increment during each Sprint.
- The Scrum Team consists of the Product Owner, Scrum Master, and Developers.

#### Daily Scrum

- The Daily Scrum is a 15-minute event for Developers.
- It is used to inspect progress toward the Sprint Goal and adapt the planned work.
- Teams may discuss progress, upcoming work, and blockers, but Scrum does not require one fixed set of status questions.

### Application architectures

#### Monolithic architecture

- A monolithic application is built and deployed primarily as one unit.
- Its interface, business logic, and data-access responsibilities may exist in the same codebase or deployment.
- A monolith can be simpler to develop, test, and deploy when an application is still small.
- As the application grows, tightly connected components can make independent changes and scaling more difficult.
- Monolithic architecture is not limited to legacy applications and can still be appropriate for modern systems.

#### Microservices architecture

- Microservices divide an application into smaller services organized around specific responsibilities.
- Services can communicate through APIs or messaging mechanisms.
- Individual services may be developed, deployed, and scaled independently when the system is designed to support this.
- Microservices can improve deployment and scaling flexibility, but they also introduce distributed-system complexity.
- A microservices architecture is not automatically the best choice for every cloud application.

### Client-server architecture

#### Client

- The client is the part of the system that a user interacts with, such as a web browser.
- In a web application, the browser requests resources and displays content created with technologies such as HTML, CSS, and JavaScript.

#### Server

- The server receives client requests and performs backend processing.
- It may execute business logic, access a database, authenticate users, or communicate with other services.
- In an ASP.NET application, server-side C# code commonly runs on the server.

#### HTTP request-response cycle

1. The client sends an HTTP request to the server.
2. The server receives and processes the request.
3. The server creates an HTTP response.
4. The client receives the response and updates what the user sees.

- An HTTP response may contain HTML, JSON, files, status information, or other resources.

### Model-View-Controller architecture

#### Separation of concerns

- Model-View-Controller, or MVC, separates an application into components with different responsibilities.
- This separation can make an application easier to organize, test, and maintain.

#### Model

- The Model represents application data, state, and domain-related behavior.
- It may work with data retrieved from a database, such as a user record.
- Depending on the application design, some business logic may be placed in separate service components instead of directly inside the Model.

#### View

- The View presents information through the user interface.
- In a web application, it generates or displays the content returned to the client.

#### Controller

- The Controller handles incoming requests or user input.
- It coordinates with Models or services and selects an appropriate response or View.
- Calling the Controller the application's “brain” can be misleading because complex business rules should not all be placed inside Controllers.

### DevOps and automation

#### Development and operations

- DevOps encourages collaboration between software development and IT operations.
- Its practices help teams build, test, deliver, operate, and improve software more consistently.
- DevOps is broader than a specific tool or job role and includes cultural, technical, and organizational practices.

#### Supporting tools and practices

- Git supports version control and collaboration by tracking changes to a codebase.
- Automated tests help verify application behavior when the code changes.
- Continuous integration and continuous delivery or deployment pipelines automate parts of building, testing, and releasing software.
- Platforms such as Azure DevOps can support repositories, automated pipelines, project tracking, and related development workflows.

## Key takeaways

- Application development covers the complete software lifecycle, not only implementation.
- SDLC phases provide structure, but their execution differs between Waterfall, Agile, and other approaches.
- Scrum organizes iterative work through Sprints, defined accountabilities, and regular inspection and adaptation.
- Architectural choices such as monoliths, microservices, client-server, and MVC solve different organizational and technical problems.
- DevOps connects development and operations through collaboration, automation, testing, and repeatable delivery practices.

## Review later

- Review the differences between Agile as a set of values and Scrum as a specific framework.
- Clarify the difference between a software architecture, an architectural pattern, and a development methodology.
- Explore when a monolithic architecture is more appropriate than microservices.
- Review how ASP.NET implements Models, Views, and Controllers in an actual C# project.
- Practice identifying the client, server, request, and response in a simple web application.