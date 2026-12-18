# How to review a contract

A contract is one screen. It says what a piece will do before any code is written. A wrong line costs a minute to fix here and a day to fix in code. Read it in this order and stop at the first thing that is wrong.

## 1. The words: is this the right problem?

The contract opens with the words it comes from: the client's, a user's, or the owner's.

- Did someone really say this? If you can't tell who, stop.
- Does the piece answer these words, or a nearby problem that is easier to build?

## 2. What users see: would you be happy with exactly this, and only this?

One line per thing a user can now do or see.

- Each line is something you could point at on a screen. "Faster reports" is not; "The report opens in under two seconds" is.
- Look for what is missing. The draft holds what was said. Your job is to notice what nobody said.
- A line marked `Changed:` or `Removed:` changes something users already have. Read its `(was: …)` part and ask: who relies on the old way?

## 3. What's out: is anything you need on this list?

These are the nearest things the piece will not do. If you expected one of them, say so now. Otherwise nobody builds it.

## 4. How to check it: could you do each check yourself?

Each line reads "When I …, then I see …".

- Each check proves one of the lines under "What users see". A line with no check will not be tested.
- You, or the client, could do the check on the dev site with no help.
- Is the case you care about most there? If not, add it.

## 5. Size: is it small enough for one test?

Size counts what the piece adds: screens, endpoints, tables, each by name.

- Nothing here that the words did not ask for.
- If one sitting can't test it all, ask for a split.

## Then

- **Right:** approve in one line, with your name.
- **Wrong:** say which line and what it should say. Don't rewrite the contract yourself.
- **Not sure:** ask one question. A piece nobody is sure about should not be built yet.

## When the piece is on dev

Open the contract again and do each "How to check it" line. Start with the lines Claude says no test covers, and the lines marked Changed or Removed. Then give one verdict: accept or reject. "Nearly right" is a new request.
