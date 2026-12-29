# Auto-Imagination

An agent skill for the moment when a feature works and you want the agent to decide what would make it easier to use.

The agent walks through one workflow, finds unnecessary work, and tests one change at a time. It keeps a change only when the original test case shows an improvement and the required behavior still works.

## Install

```sh
npx skills add andrewpiskunov/auto-imagination --skill auto-imagination
```

For manual installation, copy the [auto-imagination folder](skills/auto-imagination) into your agent's skills directory.

## Try it

**Improve a working feature**

> $auto-imagination The spreadsheet importer works. Make it easier to recover from a typo. Keep the file format and validation rules unchanged.

For example, the agent might let users correct a cell in place. It would then retry the same file to check whether one upload is enough, other values survive, and no rows are duplicated.

**Explore ideas without editing**

> $auto-imagination Walk through the checkout flow. Rank the improvements you would try and explain how to test them. Leave the code unchanged.

## Limits

By default, the agent gets up to three improvement attempts per request, including reverted attempts. It stops earlier if the goal is met or it runs out of ideas it can verify. You can set a different limit in your prompt.

The improvement loop runs locally on test data. It does not create commits, schedule background jobs, or publish changes.

[Read the full skill](skills/auto-imagination/SKILL.md)
