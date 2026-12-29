<h1 align="center">Kumar Saurav Jha</h1><p align="center">
  <strong>Full-Stack Software Engineer</strong><br>
  Java · Spring Boot · Angular · React · AWS
</p><p align="center">
  <a href="https://sauravjha20.netlify.app">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/sauravjha20">LinkedIn</a> ·
  <a href="mailto:sauravsdb91@gmail.com">Email</a> ·
  <a href="https://sauravjh20.github.io/">GitHub Pages</a>
</p>I’m Saurav. I spent three years building Java microservices at PeopleStrong. I earned my M.S. in Computer Science at California State University Channel Islands with a 4.0/4.0 GPA.

I’m based in Camarillo, California, and open to relocation across the U.S. for Java backend and full-stack roles.
What I built at PeopleStrong
Associate Software Engineer · Jun 2019 – Jun 2022

I worked on PeopleStrong Recruit. In 2019, the company reported that Recruit served 100+ organizations and processed over 1 million candidates a year.
- Built REST APIs for ID card and bank account verification so recruiters could flag incorrect details during onboarding without switching applications.
- Traced delays to a third-party ID service and added timeouts. The API reports verified, invalid, or temporarily unavailable so recruiters can tell when to retry a check and when to ask for a correction.
- Migrated legacy components to Java 17, Spring Boot, Angular, and MySQL. Restricted access to candidate records by role and optimized MySQL and PostgreSQL queries.
- Automated regression tests with JUnit and Mockito and supported Jenkins deployments of Docker containers to Kubernetes on AWS.
Selected projects
Airspace simulation · Python
I built a simulator to compare how Minimax, alpha-beta pruning, and Expectimax choose a defender’s next move as an intruder approaches restricted airspace.

In a follow-up benchmark, I combined alpha-beta pruning with move ordering. At depth 6, median decision time fell from 29.50 ms to 5.64 ms (a 5.2× speedup). The optimized search matched all 120 Minimax decisions across three search depths.
<details>
<summary><strong>When did move ordering pay off?</strong></summary>
I ran 40 seeded scenarios at depths 2, 4, and 6, timing each decision five times in CPython 3.12. These are the median results at depth 6.
Search	Time (ms)	Nodes expanded
Minimax	29.50	11,792
Alpha-beta	7.71	2,075
Ordered alpha-beta	5.64	976
At depth 6, checking promising moves first helped prune branches earlier. Ordered alpha-beta expanded 91.7% fewer nodes than Minimax.

At depth 2, all three methods expanded 25 nodes. Ordering moves added overhead, raising median time from 0.065 ms for plain alpha-beta to 0.078 ms.

Read the original alpha-beta implementation
</details>Appointment booking and AI triage · React, Node.js, MongoDB
I paired GPT-4o mini with rule-based checks to flag potentially urgent symptoms before booking. The assistant gives non-diagnostic guidance at three urgency levels — routine, urgent, and emergency.

I built 10+ REST endpoints with separate permissions for patients, doctors, and administrators. The server verifies Razorpay payments before updating a booking. View the architecture
Blood bank inventory · MySQL, PHP
Staff enter each donation once. Three MySQL triggers validate the quantity, set the last donation date, and add the units to the correct blood group’s inventory.
Tech stack
Area	Technologies
Languages	Java, SQL, Python, JavaScript, TypeScript, C, C++
Backend	Spring Boot, Spring Security, Hibernate, Node.js, Express, Kafka
Frontend	Angular, React, JavaFX
Databases	MySQL, PostgreSQL, MongoDB, Redis
Cloud and delivery	AWS, Docker, Kubernetes, Jenkins CI/CD, Git, Linux
Testing and tools	JUnit, Mockito, Maven, Postman, Jira, Bitbucket
🏆 Awards & Achievements
- 🥇 Resident Advisor of the Year (2025–2026) — CSU Channel Islands recognized my leadership and service to a community of about 40 residents.
- 🥇 First Prize — MNNIT Programming Contest
- 🏓 Inter-NIT Table Tennis Champion
- 🎓 Academic Excellence — Earned a 4.0/4.0 GPA in the M.S. in Computer Science program at CSU Channel Islands.
- 🤝 Technical Mentorship — Helped 40–50 students at MNNIT prepare for technical interviews using step-by-step diagrams to explain algorithms and data structures.
- 🎮 PUBG Mobile — Tier A Competitive Player
<details>
<summary><strong>Education and other experience</strong></summary>- CSU Channel Islands · 2025–2026. As a Resident Advisor and Lead Student Assistant, I coached student staff on responding to incidents and deciding when to escalate them.
- CSUCI Esports Lounge · 2025–2026. As an IT Services Student Assistant, I managed 15 gaming PCs, resolved sign-in, network, hardware, and software issues, and documented fixes for the team.
- Perth Airport · 2023–2024. As an Aviation Protection Officer with ISS Facility Services, I conducted security screenings, enforced access controls, and escalated risks.
- MNNIT Allahabad · 2019. I earned a B.Tech. in Electronics and Communication Engineering. My Java projects included a speech-to-sign language converter and experiments with parallel sorting algorithms.
</details>Hiring for a Java or full-stack role? Reach me at sauravsdb91@gmail.com or connect on LinkedIn.
