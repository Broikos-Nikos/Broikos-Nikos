### Nikolaos Broikos

I build language models and agents, and I measure them.

**[bslm](https://github.com/Broikos-Nikos/bslm)** is a small language model built from scratch: no pretrained weights, no Hugging Face, no API. A hand written 5M transformer encoder for intent and slot tagging, and a 72M Llama shaped decoder pretrained from random init, then taught to use tools and to retry when the first attempt fails. Bilingual, English and Greek.

It ships with its own benchmark rather than a claim. **91.2% over 570 held out tasks** against an 80% per family bar, run in 4.7 minutes. One family fails and the README says so: open fact lookup at 68%, which the benchmark then traces to retrieval rather than to the model, because the source quote carried the answer in only 60% of findable cases. Loop reliability is reported separately: 94.8% recovery after a failed first attempt, 2.8% false delivery against an under 3% bar, 0.4% wasted steps.

**[axium](https://github.com/Broikos-Nikos/axium)** is a self hosted autonomous agent that runs on your own Linux machine, down to a Raspberry Pi. Persistent memory, a background task queue, multi model cost routing, 31 parallel tools, CLI and SSH.

**[oneclaw](https://github.com/Broikos-Nikos/oneclaw)** is one agent coordinating subagents on different models, in Rust.

Before this I spent a decade shipping web applications for clients in Greece and the EU, which is where the habits come from: cost per completed task, a failure rate you can quote, and an evaluation that can actually fail.

Athens, Greece. Open to work on retrieval, agents and evaluation.
