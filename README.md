# Hi, I’m Akash B J

I build backend services with **Java, Spring Boot and Python**. My main interest is applied AI, especially how to give a language model enough context to answer a question and show where the answer came from.

I’m a final-year ECE student at **KLN College of Engineering**, Madurai, graduating in **May 2027**. I’m open to backend development and AI engineering roles.

[Portfolio](https://portfolio-seven-weld-1kqdpfwqyu.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/akash5552/) · [Email](mailto:bjakash2006@gmail.com)

## [SmartMail](https://github.com/akash-bj/smartmail-GraphRAG) · AI email assistant

When someone asks “Can we move it to Friday?”, the latest email alone may not tell you which meeting they mean. I built SmartMail (GraphSCRIBE) to find that context and draft a reply with links to the source emails.

- **Retrieval** — Spring Boot stores Zoho Mail messages in MySQL. GraphRAG combines vector search with Neo4j relationships to find relevant threads, tasks and meetings.
- **Reply generation** — Java sends the context to four CrewAI agents through FastAPI. If the Python service is unavailable, Java uses the same context to generate the draft.

[GraphRAG retrieval code](https://github.com/akash-bj/smartmail-GraphRAG/blob/main/src/main/java/com/example/ai_mail/service/GraphRagRetrievalService.java) · [CrewAI integration and fallback](https://github.com/akash-bj/smartmail-GraphRAG/blob/main/src/main/java/com/example/ai_mail/service/CrewAiClientService.java) · [Setup guide](https://github.com/akash-bj/smartmail-GraphRAG#quick-start)

## IoT projects

### [SENTINEL-AI](https://github.com/akash-bj/SENTINEL-AI) · Grain storage monitoring

I trained a Random Forest model to predict condensation risk using six hours of sensor readings plus synthetic data. A Flask dashboard shows live readings, and the system switches on a ventilation fan over MQTT when it detects an anomaly.

**Publication** · INNOVATE 2026 National Conference

### [Drowsiness detection wearable](https://github.com/akash-bj/Smart-drowsiness-Detection-and-worker-behviour-monitoring-system) · Industrial safety

After our team visited 15 manufacturing units, I wrote ESP32 firmware to collect motion, pulse and temperature readings and built a live dashboard with Flask and Firebase. Our prototype sounded an alert and demonstrated automatic machine shutdown.

**Team funding** · ₹8,500 &nbsp; · &nbsp; **Patent application** · IN202641103368

## Background

- **RGreen Technologies** · Full-Stack Developer Intern, June 2026. I built a PHP and MySQL admin panel so MediaJungle staff could publish blog posts without editing code.
- **B.E. in Electronics and Communication Engineering** · CGPA 8.58/10
- **SkillRack** · 800+ problems solved in Java, Python and SQL · Profile ID 476758
