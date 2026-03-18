---
name: review
description: Review code changes for quality, security, and correctness
disable-model-invocation: true
argument-hint: [file-or-PR]
---

Review the code changes in $ARGUMENTS (or staged/recent changes if no argument given).

Check for:
1. Correctness — logic errors, edge cases, off-by-one errors
2. Security — injection vulnerabilities, exposed secrets, OWASP top 10
3. Readability — naming, clarity, unnecessary complexity
4. Test coverage — are changes adequately tested?

Provide a concise summary with any blocking issues listed first.
