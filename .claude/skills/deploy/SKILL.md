---
name: deploy
description: Deploy the application
disable-model-invocation: true
argument-hint: [environment]
---

Deploy the application to the target environment: $ARGUMENTS

Steps:
1. Run tests to ensure nothing is broken
2. Build the application
3. Deploy to $ARGUMENTS (default: staging if not specified)
4. Verify the deployment succeeded and report status
