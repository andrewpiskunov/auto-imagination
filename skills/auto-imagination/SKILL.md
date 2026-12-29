---
name: auto-imagination
description: Find, implement, and verify small improvements to a single user workflow when the user asks you to choose what to improve ("make this easier", "keep improving it"), including after the first working version. Skip this skill when the user has specified every change.
---

# Auto-Imagination

Read the request, project rules, and requirements. Identify who needs the result, what success looks like, and what must stay the same. If you cannot choose a single workflow without clarification, ask one focused question.

If the user wants only ideas or analysis, stop after step 2. Rank the options and explain why each matters and how to test it. Change the project only when the user asks for implementation. If they ask for both a new feature and improvements, build and verify the core feature first.

## Improvement loop

Respect the user's budget. By default, allow up to three improvement attempts across the entire request, in addition to the core feature. Count earlier attempts when resuming the same task. An attempt starts with the first edit to test a hypothesis, even if you later revert it. Count independent improvements separately, even in a single edit.

1. **Find unnecessary work.** Walk through the workflow with a test case and record the baseline. If you cannot run the product, use available tests and say what you inferred from code alone. Even if everything works, imagine the shortest path to the goal. What does the user still have to repeat, correct, or finish by hand?
2. **Choose one change.** Compare ways to address the difficulty you observed. Could you remove a step or prevent an error? Weigh the expected benefit, your confidence in it, and the cost of being wrong. Before editing, decide how to verify the improvement and what behavior to preserve.
3. **Test the hypothesis.** Make the smallest change that tests the idea, repeat the baseline check under the same conditions, and run regression tests. Keep the change only if it improves the result, preserves the required behavior, and respects the constraints. Otherwise, undo only your own edits from this attempt. If they conflict with someone else's changes, stop and describe the conflict.
4. **Reassess.** Stop when the goal is met, the budget is spent, or no well-founded, testable ideas remain. Otherwise, start the next iteration immediately using what you just observed. Revisit a rejected hypothesis only if you have new evidence.

For example, if a typo forces someone to upload a spreadsheet again, highlighting the error still leaves them with a second upload. Try letting them correct the cell in place. Use the same file to verify that one upload now suffices, all other values are preserved, and no duplicates appear.

## Scope and reporting

Stay within the chosen workflow. Keep the success criteria and checks intact. Work locally. Do not schedule background jobs, create commits, send changes to external systems, or touch real data.

Briefly show what changed and how you verified it. Report the number of attempts, what you ruled out, and why you stopped. Separate observations from assumptions. Fewer steps alone do not prove that users saved time.
