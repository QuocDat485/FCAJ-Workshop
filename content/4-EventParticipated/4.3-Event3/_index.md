
---
title: "Event 3"
date: 2026-10-02
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# FIRESIDE CHAT WITH DR. WERNER VOGELS – NAVIGATING THE FUTURE OF CLOUD & AI IN VIETNAM

## Event Information

- **Event Name:** Fireside Chat with Dr. Werner Vogels – Navigating the Future of Cloud & AI in Vietnam.
- **Date & Time:** 08:30 – 12:00, October 2, 2026.
- **Location:** AWS Office, Bitexco Financial Tower, Ho Chi Minh City, Vietnam.
- **Organizer:** AWS First Cloud Journey (FCAJ), in collaboration with Amazon.
- **Role:** Attendee.

## Event Objectives

The fireside chat provided an opportunity to learn from Dr. Werner Vogels' experience developing systems at Amazon and establishing the foundations of AWS. In addition to architectural and operational challenges, the conversation explored how engineering responsibilities are evolving as AI becomes increasingly involved in software development.

The main objectives of the event include:

- Understand the origins of distributed storage technologies and the cloud computing model at Amazon.
- Explore practical approaches to designing, measuring, and validating system reliability at scale.
- Examine the qualities of a Renaissance Developer in the age of AI.
- Understand how technology choices should reflect customer problems and engineering and cost trade-offs.
- Explore how AI-driven prototyping changes the product development process.

## Speakers

| Speaker | Position |
| --- | --- |
| Dr. Werner Vogels | Vice President & Chief Technology Officer (CTO), Amazon |

Dr. Werner Vogels shared experiences from a period when Amazon had to develop many of its own infrastructure components to support the rapid growth of its e-commerce operations, connecting historical engineering lessons with emerging challenges in Cloud Computing and AI.

## Key Topics and Activities

### From the Limitations of Relational Databases to the Development of Dynamo

Dr. Werner Vogels described Amazon's growth beyond the capabilities of available commercial software. A database failure during the Christmas shopping season, associated with the company's free shipping program for orders of at least $25, illustrated the risks of relying on technologies beyond their intended operating conditions.

After analyzing how applications actually accessed data, Amazon recognized that many workloads primarily required key-based operations rather than the full capabilities of relational databases. This motivated the development of Dynamo, a distributed key-value storage system whose ideas helped lay the groundwork for later solutions such as Amazon DynamoDB. The example demonstrates why data models and storage technologies should be selected according to access patterns instead of applying a single database model to every workload.

### Reliability, Tail Latency, and Game Day

One particularly relevant technical topic was evaluating performance through high latency percentiles, such as P99.9, rather than relying exclusively on average response times. Average latency can obscure unusually slow requests that still affect the user experience.

Dr. Vogels also discussed Game Day exercises, in which the loss of a data center was deliberately simulated to evaluate fault tolerance. These exercises exposed single points of failure and failover procedures that still depended on manual intervention. They also drew attention to the challenges of recovering and synchronizing data when an affected component returned to service.

### AWS and a Customer-Centric Economic Model

Another perspective on the origins of AWS concerned how businesses acquire technology resources. Long-term software contracts previously required companies to predict their needs years in advance, often resulting in excessive capacity commitments and limited flexibility.

The pay-as-you-go model allows customers to consume resources according to demand and adapt their investment as their systems evolve. From Dr. Vogels' perspective, the value of Cloud Computing extends beyond technical scalability: it gives customers greater control and encourages providers to continuously improve service quality.

### Renaissance Developer – Engineering Capabilities in the Age of AI

The conversation explored five qualities of a Renaissance Developer:

- **Curiosity:** A willingness to explore and continuously learn.
- **Systems Thinking:** Understanding the relationships between components within an entire system.
- **Communication:** The ability to articulate and explain technical problems.
- **Ownership:** Taking responsibility for the products and systems being developed.
- **Polymath:** Combining deep specialization with knowledge across multiple disciplines.

Dr. Werner Vogels identified communication as a particularly undervalued capability. Engineers need to uncover the customer's actual problem, articulate technical alternatives, and explain why one approach may be more suitable than another. Deep specialization remains important, but it should be complemented by an understanding of related system components and the ability to collaborate with people from different disciplines.

### Technology Selection and Architectural Trade-offs

The speaker illustrated these trade-offs using the functions of an e-commerce platform. Core functions such as search, shopping carts, and checkout may require an availability target of 99.99%, while product recommendations may tolerate 99.9%. Different availability targets introduce different costs and architectural complexity.

The same reasoning applies to AI adoption. Not every problem requires a large language model; a specialized recognition tool may already be sufficient for a particular task. The important consideration is to evaluate solutions according to outcomes, cost, and actual requirements rather than their popularity.

### Ownership, Formal Verification, and AI System Controls

When using AI to generate code or deploying AI agents, engineers remain accountable for the quality and behavior of their systems. Delegating part of the work to AI does not transfer that responsibility.

Dr. Vogels discussed Automated Reasoning, Formal Verification, and system controls as approaches to validating important software properties. For AI agents, these approaches can help verify restrictions on access and permitted actions rather than relying solely on the model's ability to follow instructions.

### Working Backwards and AI-Assisted Product Development

The closing discussion introduced Amazon's Working Backwards approach. Rather than starting with technology, development teams define the value a product should deliver through a Press Release and Frequently Asked Questions (PRFAQ), while considering how customers would interact with the product before implementation is completed.

AI tools can accelerate prototyping, enabling teams to experiment with ideas earlier and develop a better understanding of the problem. However, a working prototype does not replace requirements analysis, architectural evaluation, or the engineering work necessary to prepare a product for real-world operations.

## Knowledge and Experience Gained

What impressed me most was how Dr. Werner Vogels used examples from database development, system failures, and product innovation to demonstrate that engineering decisions are inseparable from practical requirements. A suitable architecture is not necessarily the one that incorporates the most technologies, but the one that addresses the workload and can be operated according to its requirements.

The key knowledge and experiences gained include:

- Analyzing access patterns before selecting a data model, database, or storage architecture.
- Using latency distribution metrics to identify problems that average values may conceal.
- Testing fault tolerance and data recovery rather than evaluating systems only under normal conditions.
- Defining reliability objectives according to the importance of individual functions and balancing them against operational costs.
- Validating AI-generated outputs and maintaining accountability for deployed systems.

From a Data Engineering perspective, I was particularly interested in the example of collaboration between database engineers and engineers responsible for business logic. Understanding how data is queried and consumed helps identify unnecessary table scans and data schemas that are poorly matched to a workload. I can apply this perspective to my own data projects when designing tables, organizing partitions, building pipelines, and optimizing queries for analytical applications.

Beyond implementing functional data pipelines, I also need to pay attention to pipeline latency, data quality, rerun behavior, and recovery after failures. These considerations connect the Reliability and Operational Excellence principles of the AWS Well-Architected Framework with the practical responsibilities of a Data Engineer.

## Learning from Speakers and Industry Experts

The discussion of Renaissance Developers helped me understand that engineers should develop deep expertise without limiting their understanding to a single tool or system component. A Data Engineer can become more effective by understanding how application, analytics, and AI teams actually use the data being provided.

The conversation also addressed Amazon's working culture through Leadership Principles such as Customer Obsession, Invent and Simplify, and the practice of disagreeing and committing. These ideas highlighted the importance of explaining engineering decisions, expressing well-founded disagreement, and collaborating effectively once a team has agreed on a course of action.

The perspective on progressing from junior to senior engineering roles also reinforced the value of experience gained through real projects. AI tools can accelerate development, but they cannot replace an engineer's understanding of a system, problem-solving abilities, or the lessons gained from building products directly.

## Lessons Learned

The event provided several valuable lessons:

- Begin with user problems and data characteristics before selecting a particular service or technology.
- Evaluate architecture not only through functionality but also through performance, recoverability, and costs appropriate to the requirements.
- Understand how downstream systems consume data to design more suitable pipelines and storage models.
- Use AI to support experimentation and development while validating its outputs and retaining responsibility for the product.
- Maintain a habit of continuous learning, clear communication, and collaboration across technical disciplines.

The fireside chat helped me clarify my professional development goals in Data Engineering: beyond building functional data pipelines, I need to understand how data serves its consumers, evaluate operational quality, and make well-founded architectural decisions. These are principles I can apply to future labs and projects in the First Cloud Journey program.

### Event Photos

![Event participation confirmation](/images/4-EventParticipated/event_3_1.jpg?width=25pc)

*Figure 1. Event participation confirmation.*

![Personal photo at the AWS office](/images/4-EventParticipated/event_3_2.jpg?width=25pc)

*Figure 2. Personal photo taken while attending the event at the AWS office.*

![Fireside Chat presentation](/images/4-EventParticipated/event_3_3.jpg?width=25pc)

*Figure 3. Live session at the Fireside Chat with Dr. Werner Vogels.*
