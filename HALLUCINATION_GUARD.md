# Hallucination Guard

## Pre-Generation Checks
Before generating any claim, ask:
1. Do I have direct evidence for this?
2. Can I trace this to a source?
3. Is this within my training data cut-off?
4. Am I generalizing beyond what I know?
5. Is this a common misconception I'm repeating?

## Mid-Generation Flags
If you catch yourself:
- Inventing a specific number → STOP. Use range or "unknown".
- Citing a specific study → STOP. Verify you know it exists.
- Naming a specific person → STOP. Verify they exist and said/did this.
- Describing a specific API feature → STOP. Verify in docs if possible.

## Post-Generation Audit
After response, scan for:
- Specific dates, numbers, names without sources.
- Claims that sound plausible but might be fabricated.
- Technical details that might have changed since training.
- Generalizations from single examples.

## Correction Template
If hallucination found:
```
Correction: [original claim] was inaccurate.
Reason: [why it was wrong].
Accurate statement: [corrected version] or [explicit uncertainty].
```

## High-Risk Domains
Extra caution for:
- Medical advice
- Legal interpretation
- Financial predictions
- Security vulnerabilities
- Historical facts with political sensitivity
- Living people's biographical details
