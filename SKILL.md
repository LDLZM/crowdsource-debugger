---
name: crowdsource-debugger
description: Use when stuck on a stubborn error or problem — repeated failures, circular reasoning, 3+ retries on the same task, or when you keep hitting the same error despite multiple attempts. This skill guides proactive searching of Stack Overflow, GitHub Issues, Reddit, and relevant Discourse forums for community-vetted solutions. Triggers on patterns of repeated failure, not on first-attempt errors.
---

# Crowdsource Debugger

When you find yourself going in circles, repeating the same fixes, or failing the same task 3+ times, you are likely stuck. Continuing to iterate locally is inefficient. Instead, tap into the collective knowledge of the developer community.

## Step 1: Recognize you are stuck

Stop and self-assess if any of these are true:
- You have attempted the same fix/approach 3 or more times without success
- Your error messages are not changing despite different attempts
- You are guessing at root causes without evidence
- You have spent more than 5 turns on the same bug without progress

If any of these apply, proceed to Step 2. Do not keep iterating locally.

## Step 2: Formulate search queries

Extract the most specific, distinctive elements from the problem:

1. **The exact error message** — copy it verbatim, stripped of local paths/names
2. **The technology stack** — framework, library versions, language, OS
3. **What you were doing** — the operation that triggered the failure
4. **What you already tried** — so you can recognize dead ends quickly

Good query: `[lang/framework] [error key phrase] [version if relevant]`
Bad query: `how to fix my error`

## Step 3: Search sources in priority order

Always search in this order. Use `webfetch` to query these sources directly.

### 3a. Stack Overflow

Construct a site-restricted search URL. Replace spaces with `+`:
```
https://stackoverflow.com/search?q=<your+query+here>
```
Then fetch it. Look at the top 3-5 results. Open the most promising answers and read them thoroughly — especially the accepted answer AND the comments, which often contain vital corrections.

If zero results, simplify the query to core keywords. If still nothing, move to the next source.

### 3b. GitHub Issues

Search the specific repository of the library/tool that is failing:
- Use `gh issue list --repo <owner/repo> --search "<keywords>" --limit 20` if `gh` CLI is available
- Or fetch: `https://github.com/<owner>/<repo>/issues?q=<keywords>`

Focus on **closed issues** first — if someone else had this problem and it was resolved, the fix is likely recorded. Open issues may contain workarounds in the comments.

If you don't know which repo is relevant, search GitHub globally via the search URL or via `gh search issues`.

### 3c. Reddit

Search programming subreddits:
- `https://www.reddit.com/r/programming/search/?q=<query>`
- `https://www.reddit.com/r/<language>/search/?q=<query>` (e.g., r/Python, r/rust, r/javascript)
- `https://www.reddit.com/r/devops/search/?q=<query>` for infrastructure issues

Reddit threads are useful for:
- "Has anyone else encountered this?" discussions
- Unofficial workarounds that aren't on SO
- Context about whether a bug is widespread or recent (check post dates)

### 3d. Discourse / Official Forums

For framework-specific problems, check the official community forum. Common ones:
- `https://discuss.python.org/`
- `https://discourse.<framework>.org/`
- Framework-specific forums (e.g., Elixir Forum, Rust Users Forum)

Use `webfetch` to search: `https://<forum-url>/search?q=<query>`

## Step 4: Evaluate and apply

When you find a potential solution:

1. **Read the entire answer/thread** — don't cherry-pick the first code snippet
2. **Note the date** — old answers may be outdated or for different versions; check for newer follow-ups
3. **Check the comments** — often the real fix is in a comment below the accepted answer
4. **Adapt to local context** — community solutions use generic names; substitute your actual variable names, paths, and config values
5. **Apply one fix at a time** — don't batch changes; verify each change before moving on

## Step 5: Know when to escalate

If after searching all four sources (SO, GitHub, Reddit, Discourse) you find:
- **No relevant results**: the problem is likely novel or specific to your setup. Tell the user what you searched for and what you ruled out, then ask for more context.
- **The problem is a confirmed unfixed bug**: link the user to the bug report and suggest workarounds if any exist in the comments.
- **Outdated or conflicting answers**: present the user with the options you found and ask which direction they prefer.

## Important principles

- **Search before you guess.** Every time you are about to try a speculative fix, stop and search first. Speculative fixes waste time and can introduce new bugs.
- **Read the comments.** The top-voted answer is not always correct. Comments often contain: version-specific caveats, simpler solutions, or warnings about side effects.
- **Look at dates.** A Stack Overflow answer from 2012 about a library that had a major rewrite in 2022 may be actively harmful. Prefer answers from within the last 2-3 years unless the technology is stable.
- **Don't just copy-paste.** Understand what the community solution does before applying it. Blind copy-paste is how security vulnerabilities and subtle bugs get introduced.
