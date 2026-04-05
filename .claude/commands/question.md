# /question [topic]

Before running `/ask`, suggests which question type would generate the most fertile insight.

## Process

1. **Read `wiki/_index.md`** and identify articles relevant to [topic]

2. **Diagnose the knowledge state** on the topic:
   - How many articles cover it? (coverage)
   - Are there documented tensions? (contradictions)
   - What is the average `interpretation_confidence`? (certainty)
   - Are there challenging sources on the topic? (adversarial coverage)

3. **Select question type** based on diagnosis:

   | State | Recommended type | Why |
   |-------|-----------------|-----|
   | Low coverage (1-2 articles) | Descriptive: "What is X?" | Build the model first |
   | Good coverage, no tension | Adversarial: "Where does X fail?" | Find the blind spot |
   | Tension documented | Comparative: "How do X and Y relate?" | Resolve the contradiction |
   | High coverage, high confidence | Cross-domain: "What does X imply for domain Y?" | Emergence territory |
   | Coverage from one cluster only | Lateral: "Which other fields have solved a problem like X?" | Diversity of evidence |
   | Synthesis articles with `interpretation_confidence: low` | Falsifiable: "What would have to be true for X to be wrong?" | Epistemic check |

4. **Generate 3-5 candidate questions** of the recommended type, ordered from most to least likely to produce a novel insight.

5. **Report:**
   ```
   TOPIC: [topic]
   KNOWLEDGE STATE: [coverage N articles, tension: yes/no, avg confidence: high/medium/low]
   RECOMMENDED TYPE: [type + reason]
   
   CANDIDATE QUESTIONS (ordered by expected insight value):
   1. [question] — [why this one]
   2. [question]
   3. [question]
   ```

## When to run

- When you're not sure what to ask next
- When the last several `/ask` sessions returned similar answers (possible echo chamber)
- When `/lint-epistemic` reports hub articles with high reads but low utility score
