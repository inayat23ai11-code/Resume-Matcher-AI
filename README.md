resume-matcher-ai: Week 1, Task 1 (Synthetic Data Foundation)

This project provides a reproducible synthetic dataset for building an AI resume matcher. A seeded Python generator creates 300 candidates, 60 job postings and 1,200 application outcomes spanning January to June 2026, saved as JSONL files.

The data includes realistic messiness, such as mixed casing, skill aliases (e.g. "Node.js" and "NodeJS"), fresh graduates and sparse profiles. Shortlisting depends on skill match and experience, not city.

Automated pytest tests confirm that two runs with seed 42 produce byte-identical files, and check record counts, data integrity and messiness. The project runs on a normal laptop CPU with no paid API keys, and a single command (python run.py) generates the data and runs the tests after setup.