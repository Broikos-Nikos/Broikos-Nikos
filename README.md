### Nikos Broikos

**AI architect. Product owner. One-man army.**

I build production AI systems for businesses, on top of twelve years of shipping the software they run on: 30+ sites and e-shops, custom ERP and CRM, and 5 products of my own. An MSc in artificial intelligence came first and an MBA came last, so every build starts from the number it should move.

**What I do well as an AI engineer**

* **Agents that survive real work.** Systems that look at what came back, decide, retry and escalate, with tool use, memory and model routing by cost.
* **Evaluations that can actually fail.** Test sets drawn from production logs, failure modes counted, and a clear answer to whether a difference between two models is real or noise.
* **Retrieval people can trust.** Chunking, bilingual Greek and English search, and answers built only from what the person asking is allowed to read.
* **Cost and speed as engineering problems.** Caching, token cost, tail latency: measured on real traffic patterns, not assumed.
* **Guardrails between a model and your systems.** A model's output is checked before it touches a database or a customer.
* **Training, not only prompting.** Small models trained from scratch and fine tuned with LoRA, and the measurement that shows where tuning helps and where it hurts.

**The work, by name**

Agents: [agentscope](https://github.com/Broikos-Nikos/agentscope), five days of an AI
coding agent building seven projects and logging its own failures, and
[gamebait](https://github.com/Broikos-Nikos/gamebait), three lures planted in a mock
cloud account against a local AI attacker.

Evaluations: [evalkit](https://github.com/Broikos-Nikos/evalkit), where a published
comparison of two models turns on 5.3 rows out of 10,578;
[evalbar](https://github.com/Broikos-Nikos/evalbar), a pass rate with its exact
interval on your own cases; [logs-to-evals](https://github.com/Broikos-Nikos/logs-to-evals),
a production log turned into a test set; and
[measurelayer](https://github.com/Broikos-Nikos/measurelayer), the same forty questions
answered with the schema alone and with the business rules.

Retrieval: [chunkline](https://github.com/Broikos-Nikos/chunkline), what a 1,024 token
default really holds in Greek, and
[retrievalbench](https://github.com/Broikos-Nikos/retrievalbench), three chunking
policies over the same 192 queries.

Cost and speed: [promptcost](https://github.com/Broikos-Nikos/promptcost), a real
contract against a real price list; [semcache](https://github.com/Broikos-Nikos/semcache),
a semantic cache measured on requests its thresholds were never chosen on;
[gatewaylab](https://github.com/Broikos-Nikos/gatewaylab), where a closed loop harness
reports 32.5ms at p95 on a server that stalls for 400ms; and
[tokenlab](https://github.com/Broikos-Nikos/tokenlab), what tokenizers do to Greek text
and what it costs.

Guardrails: [sqlguard](https://github.com/Broikos-Nikos/sqlguard), SQLite's own query
plan judging 6,000 generated queries; [actionlayer](https://github.com/Broikos-Nikos/actionlayer),
nine typed actions against raw SQL on a shop database; and
[trapline](https://github.com/Broikos-Nikos/trapline), what a bot trap costs the person
who sets it.

Training: [watch-it-think](https://github.com/Broikos-Nikos/watch-it-think), a
transformer trained from nothing and running in your browser, and
[sqltune](https://github.com/Broikos-Nikos/sqltune), what a LoRA adapter adds to a small
model that already writes SQL.

Every number in my repositories is produced by code in that repository and can be re-run by anyone. The evidence, with video walkthroughs: [broikos.gr/github-projects](https://broikos.gr/github-projects).

Athens, Greece. In person or remote, EU and global.
