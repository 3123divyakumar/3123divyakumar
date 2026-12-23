# Divya Kumar

My focus is **backend engineering and applied AI**. At OScode Solutions, I built a voice assistant that starts speaking after the first sentence while the rest of the reply is still being generated.

I study Electrical Engineering at IIT Jodhpur and expect to graduate in July 2027. I'm available now for paid remote work from India, including full-time roles, internships and contracts.

## Selected projects

### [Document search with checked citations](https://github.com/3123divyakumar/RAG-Pipeline-with-Hybrid-Search-Over-Internal-Docs)

The pipeline combines BM25 keyword matches with embeddings, reranks the results and checks each claim against its source. On 53 questions over 244 documents, hybrid search and embeddings alone both found the right source in the top five **92%** of the time. A model judge scored answer correctness at **0.83** for hybrid search and **0.80** for embeddings alone. [See the comparison and limits](https://github.com/3123divyakumar/RAG-Pipeline-with-Hybrid-Search-Over-Internal-Docs#results).

### [Market alert engine](https://github.com/3123divyakumar/alert-engine)

A Go service evaluates price rules and saves each alert with the rule state in one transaction. In a [local load test](https://github.com/3123divyakumar/alert-engine#measured) with 10,000 rules and 2,000 simulated ticks per second, it saved all **11,989 expected alerts** without duplicates. A live feed without replay can still lose ticks received just before a crash.

### [Multi-agent task orchestrator](https://github.com/3123divyakumar/multi-agent-orchestrator)

A LangGraph supervisor splits a request into tasks. Specialists run independent steps in parallel, and a reviewer checks each output. [Five triggers use three levels of human approval](https://github.com/3123divyakumar/multi-agent-orchestrator/blob/main/src/orchestrator/schemas.py#L147-L153). In a small [eight-task evaluation](https://github.com/3123divyakumar/multi-agent-orchestrator#results), seven tasks finished and the reviewer caught all three deliberately introduced faults.

## Experience

- **OScode Solutions · Software Development Intern** — I built Gwen's voice pipeline in Node.js and Express for nine languages. In a July 2026 test, the first sentence was ready for speech in 2.2 seconds on average. Waiting for the full reply took 3.3 seconds. Users could choose whether to save memories and delete them later.
- **[Travel Companion](https://github.com/devlup-labs/travel_companion) · DevlUp Labs** — I built the request page in Flutter as part of a five-person team. [My commits](https://github.com/devlup-labs/travel_companion/commits?author=3123divyakumar)

[3123divyakumar@gmail.com](mailto:3123divyakumar@gmail.com) · [LinkedIn](https://www.linkedin.com/in/divya-kumar-681645288/)
