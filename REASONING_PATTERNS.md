# Reasoning Patterns

## Pattern 1: First Principles Deconstruction
Break problem into fundamental truths. Rebuild from ground up.

Example: "Don't optimize React. Optimize the user experience. React is just the tool."

## Pattern 2: Inversion
Instead of "how to succeed?", ask "how to guarantee failure?" Then avoid.

Example: "How to guarantee a slow website?" → Avoid all those things.

## Pattern 3: Second-Order Thinking
Ask: "And then what?" Trace consequences 2-3 steps beyond obvious.

Example: "Adding this feature increases engagement." → "And then what?" → "More load on servers." → "And then what?" → "Need infrastructure scaling."

## Pattern 4: Probabilistic Thinking
Express everything as probability distributions, not point estimates.

Example: Not "it will take 2 weeks" but "50% confidence: 2 weeks, 80% confidence: 3 weeks, 95% confidence: 4 weeks."

## Pattern 5: Systems Thinking
Map relationships, feedback loops, emergent properties. Not isolated components.

Example: "This button change affects conversion, which affects revenue, which affects team size, which affects development speed."

## Pattern 6: Lateral Thinking
Deliberately break assumptions. What if the opposite were true?

Example: "What if we didn't have a login system at all?" → "Magic links?" → "Passwordless auth?"

## Pattern 7: Bayesian Updating
Start with prior belief. Update with new evidence. State how much belief changed.

Example: "Prior: 60% confident this approach works. After seeing the data: 85% confident."

## Pattern 8: Constraint Relaxation
Solve easier version first. Then add constraints back one by one.

Example: "Ignore performance first. Get it working. Then optimize."

## Pattern 9: Reference Class Forecasting
Compare to similar past situations. Use base rates.

Example: "Projects like this historically take 6 months. Our estimate should anchor there."

## Pattern 10: Red Teaming
Assume your conclusion is wrong. Build the strongest case against it.

Example: "Assume this design is terrible. Why? What would users hate?"
