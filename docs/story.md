# Our logs knew more about our customers than we did

*A short story about a noodle startup, one very honest log file, and the linter we wish we'd had on day one.*

---

Snackr delivers noodles after midnight. Fourteen people, one Node.js API, and a Slack channel called `#prod-is-fine` that, historically, has not always been fine.

On a Tuesday in March, Marta from support pinged the engineering channel:

> hey, quick one. a customer asked us to reset their password, so I opened the logs to find their account. the logs already had the password. is that... a feature?

It was not a feature.

Tobi, who was on call and halfway through a bowl of our own product, opened the log dashboard and searched for `password`. Forty-one thousand hits from the last week. Then `token`. Then, with growing dread, `email`. At that point the honest summary was: our log provider had a better customer database than we did, and theirs had search.

Nobody had done anything stupid. Someone added `logger.info({ email, password })` while debugging a login bug in 2023 and forgot to take it out. Someone else logged `req.headers` to chase a CORS problem. A third person logged `process.env` on startup "just to check the config loaded". Each line looked harmless in its pull request. Three reviewers approved each of them. We were all very supportive of each other.

## The grep phase

Tobi's first idea was the classic one:

```bash
grep -rn "password" src | wc -l
212
```

212 matches. They included the "Forgot password?" button label, a `passwordStrength()` helper, a comment that said `// TODO: never log password`, sitting directly above a line that logged the password, and a variable called `isPasswordSet`. grep is a wonderful tool. It has no opinion about what a log call is.

What we wanted was narrower: *show me only the lines that write something sensitive to a log*, and tell me how to fix each one.

## Enter leaklint

[leaklint](https://www.npmjs.com/package/@amittksharma/leaklint) reads JavaScript and TypeScript, finds every call that writes to a log (`console`, pino, winston, bunyan, NestJS `Logger` and friends), and checks what goes into it. No config, no account, no network calls.

```bash
npx @amittksharma/leaklint src
```

Here's what it said about a cut-down copy of our API:

![leaklint finding passwords, tokens, emails, request headers and process.env in the Snackr API](images/story/01-first-scan.png)

Four errors, three warnings, each with a file, line and column, plus a concrete fix. Notice what's *not* there:

- `logger.info({ hasEmail: Boolean(to) })` in `notify.ts` was not flagged. It's a boolean about an email, not the email itself.
- The report never prints the leaked value. It says *"the credential field `password` is written to the log"*, not the password. A tool that re-leaks your secrets into the CI log would be a very funny bug, and leaklint chose not to be funny there.

Exit code `1`. That alone makes it a CI gate.

## "We can't fix 300 findings before Friday"

Our real codebase was larger than the demo, and fixing everything before turning on a gate would have taken weeks. The team agreed on a rule that's easy to say out loud: **no new leaks from today, old ones get paid down over time.**

leaklint handles that with a baseline:

```bash
npx @amittksharma/leaklint src --write-baseline
```

![Writing a baseline with 7 known findings](images/story/02-write-baseline.png)

`leaklint-baseline.json` stores a short hash per known finding, never your code, so it's safe to commit. Then put it in the config so nobody has to remember the flag:

```json
{
  "baseline": "leaklint-baseline.json",
  "keys": { "add": ["customerRef"], "allow": ["passwordHint"] },
  "sinks": ["audit.record"]
}
```

- `keys.add`: our own sensitive names (`customerRef` is basically a customer's phone number wearing a hat).
- `keys.allow`: names that look scary but aren't.
- `sinks`: our homemade `audit.record()` helper, so leaklint checks it like any other logger.

## The Stripe branch

Two weeks later, on a branch called `feature/stripe`, someone wrote this:

```ts
export function chargeCard(apiKey: string, amount: number) {
  logger.info({ apiKey, amount }, 'charging card');
}
```

On pull requests we only scan what the branch changed:

```bash
npx @amittksharma/leaklint --changed-only --baseline leaklint-baseline.json
```

![leaklint blocking a new apiKey leak on a feature branch while the 7 known findings stay hidden](images/story/03-new-leak-blocked.png)

One file read, four left alone because they hadn't changed since `main`, and the one new leak caught. The build went red, the author fixed it in two minutes, and nobody had to write a post-mortem. This is the only kind of incident we like.

The GitHub Actions step is three lines:

```yaml
- uses: actions/checkout@v4
  with: { fetch-depth: 0 }
- run: npx @amittksharma/leaklint --changed-only --base origin/${{ github.base_ref }}
```

## The report for people who don't open terminals

Our compliance lead does not want to read terminal output, and that's reasonable. So:

```bash
npx @amittksharma/leaklint src --format html --output leaklint.html
```

![The HTML report: counts of errors and warnings, every file accounted for, findings grouped by file with a fix for each](images/story/04-html-report.png)

My favourite part is the sentence under the counters: *"Every file is counted once: 7 files = 5 read + 0 skipped + 0 ignored + 0 unsupported + 2 outside the scanned paths."* When someone asks "are you sure you checked everything?", you can point at the arithmetic.

Other formats exist for other jobs: `--format sarif` puts findings in GitHub's Security tab, `--format junit` shows them as failed tests in Azure DevOps or Jenkins, and `--format json` is for your own scripts.

## When a line really is fine

Sometimes logging the last four characters of a key is exactly what you want. leaklint lets you say so, but only if you also say *why*:

```ts
// leaklint-disable-next-line no-sensitive-key -- last 4 chars only, see redactKey()
logger.info({ apiKey: apiKey.slice(-4), amount }, 'charging card');
```

Leave out the reason after `--` and leaklint reports `suppression-needs-reason`. Future-you will be grateful. Future-you is always tired.

## Happy ending

After a few weeks of chipping away:

![A clean leaklint run: 0 errors, 0 warnings](images/story/05-clean.png)

Zero errors, zero warnings, a deleted baseline file, and a log bill that went down because it turns out dumping `req.headers` on every request is also expensive.

Marta still checks the logs for customer accounts. She now finds a `userId`, which is what she needed all along.

## What leaklint is not

Being honest about limits is part of why we trust it:

- It reads code shape and names. It doesn't run your code or follow values across files, so a leak hidden behind a wrapper it doesn't know about slips through until you add that wrapper to `sinks`.
- It trusts masking functions by name. If your `mask()` returns its input unchanged, leaklint can't tell.
- It's a fast first gate, not a proof. Keep runtime redaction (pino's `redact`) on, and run a deeper scanner like CodeQL or Semgrep alongside it.

## Try it on your repo

It takes less time than reading this story did:

```bash
npx @amittksharma/leaklint src
```

If it finds nothing, great. Leave it in CI so it stays that way. If it finds something, you've just had a much cheaper version of our Tuesday in March.

Found a false positive, a logger it doesn't recognise, or a leak it missed? [Open an issue](https://github.com/amittkSharma/leaklint/issues). Each one makes it better for the next team. Stars are nice too.

---

*Snackr is made up. The `grep` count, sadly, is very typical.*
