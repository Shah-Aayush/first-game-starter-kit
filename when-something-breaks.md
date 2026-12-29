# When something breaks

Asking the AI to "just fix it" often gives you a guess. These steps find the reason first. They work for a game, a website or any other app.

## Copy this

> Something is wrong: (what you see, with a screenshot).
> Don't fix it yet. First make it happen again. Then change one thing at a time, until you know when it happens and when it doesn't.
> Explain in simple words how you built this part, and which step goes wrong. Show me the proof.
> Then make the smallest fix, do the same steps again, and add a test that fails without the fix.

## The five steps

1. **Make it happen again.** If you can't, you can't know that it's fixed.
2. **Change one thing at a time.** Another page, another button, another device. What is always there when it breaks?
3. **Make it tell you what it sees.** One line with the numbers the program is using right now.
4. **Ask how that part was built.** The mistake is often between two parts that are both fine alone.
5. **Fix it, and do the same thing again.** The same steps as before, not new ones.

## Logs an AI can read

Copy these lines into your `CLAUDE.md`:

```
## Logs
- Write logs to one file, one line for each event, as JSON.
- Use the same names every time: time, part, event, id. Everything that belongs together has the same id.
- Write what the program believes, with units, like {"part":"cart","event":"total","items":3,"price_rupees":0}
- Search the log file first (grep). Never paste all of it into the chat.
- Never log passwords, keys or personal details.
- Take the extra lines for one bug out again after the fix.
```

## Read more

- Claude Code: [best practices](https://code.claude.com/docs/en/best-practices), ask for proof and fix the cause
- OpenHands: [debugging AI generated code](https://www.openhands.dev/blog/debugging-ai-generated-code)
- [agent-tail](https://github.com/gillkyle/agent-tail), one place for logs that an agent can search
- Better Stack: [log formatting](https://betterstack.com/community/guides/logging/log-formatting)
- [Keeping logs short for an agent](https://dev.to/astralgeek/trimming-log-output-before-handing-it-to-a-coding-agent-4o9p)
