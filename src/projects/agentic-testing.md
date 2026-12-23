---
layout: post.njk
title: Agentic Testing
description: How we built the Tests module in Software Factory and taught a browser agent to run our end-to-end tests.
date: 2026-12-22
tag: software
---

# Agentic Testing

Twice a week, the engineers at 8090 would get together for an hour to test Software Factory. We'd split up the test cases and go through them manually. Eventually we were adding features faster than we could get through the list.

We'd built the Tests module in Software Factory to keep track of all these cases. Since we'd already written out the steps for another engineer to follow, we figured we'd see how far a browser agent could get with the same instructions.

## What does the agent do?

Say you're testing whether you can rename a project. You change the name, hit save and see the new name in the sidebar. Looks good. What happens when you refresh the page?

That last step is worth spelling out in the test case. If the old name comes back, you want to know about it.

I work on the sandboxes where the agent runs these tests. You give it a test run, the environment to use and any setup instructions it needs. It goes through the steps in a browser and records what happened for each case. You can review the evidence, log a bug and link it to a work order for the fix.

[Read the Tests module documentation](https://docs.8090.ai/modules/tests)

[Back to projects](/#projects)
