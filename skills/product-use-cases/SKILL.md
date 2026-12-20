---
name: product-use-cases
description: Put yourself in the shoes of a product's real users to find the use cases that matter most, then turn them into concrete, runnable test flows. Use this whenever you're asked to test, QA, review or validate a product, feature, app, API, website or prototype from a user's point of view. Also use it for "what would a user do here", "find the use cases", "write test scenarios", "dogfood this" or "is this ready to ship".
---

# Product Use Cases

## 1. Understand the product

Before you imagine any users, collect evidence about what the product is and who it's for:

- What it says it does: landing page, README, docs, onboarding text, pricing tiers.
- What it actually does: the UI, the routes or endpoints, the data model, feature flags.
- Who it's aimed at: wording, examples, integrations, price point, and any analytics or support tickets you've been given.

Write a one-paragraph product summary and a list of **core jobs**: the three to seven things a person would hire this product to do.

## 2. Build a small set of grounded personas

Create two to five personas. Each one should differ from the others in a way that changes how they use the product. A different name or job title alone isn't enough. Useful ways to make them differ:

- **Goal**: what they're trying to get done right now.
- **Context**: device, time pressure, interruptions, whether they're doing it alone or with a team.
- **Expertise**: new to this kind of product vs. switching from a competitor vs. a power user.
- **Stakes**: what it costs them if it fails (mild annoyance, lost money, lost data, embarrassment in front of a client).
- **Vocabulary**: the words *they* would use, which are often not the product's terms.


Persona format:
```
### <Short label, e.g. "Rushed freelancer invoicing from phone">
- Goal right now:
- Arrives from: (search, email link, a teammate's invite, ...)
- Knows / doesn't know:
- Context & constraints:
- What failure costs them:
- Words they'd use:
```


## 3. Walk in their shoes and write the test flows

Do this for one persona at a time.

**Narrate first.** Before you look closely at how the product is meant to be used, briefly narrate the persona's session in the first person:

- What event made them open the product?
- What do they expect to see first? What do they click or type first?
- Where would they hesitate, misread a label, or pick the wrong path?
- What does "done" look like to them? How would they know it worked?
- What would make them give up or lose trust?

**Compare the narration with the real product.** Write down each **friction point**: any place where what the user expects differs from what the product does. Friction points are the most valuable thing this skill produces. Each one is a likely bug, a UX problem or a missing feature.

**Turn the walkthrough into flows.** The path the persona naturally takes toward their goal becomes a test flow. Each friction point becomes either its own flow or a variation on one. A persona usually yields one to three flows. Ten thorough flows beat fifty shallow ones, so don't write a flow for something no persona would really do.

Write each flow in terms of what the user does and sees, not how the system is built. This keeps the flows meaningful even after the implementation changes.

```
### TF-<n>: <persona> - <what they're trying to do> (<core job>)
Why: <one line: the persona's goal or the friction point this checks>
Setup: <account state, data, device>
Steps:
  1. <user action> - <what they should see>
  2. ...
Also try: <one or two unhappy paths>
```

## 5. Run the flows

Run every flow, using a browser, an API client or the codebase, whichever reaches the product the way a user would. If you're missing access, credentials or test data, ask for it before you start rather than skipping a flow.

Your job is to record what happened, not to judge it: the person reading the results decides what counts as working. For each flow, record as you go:

- **What the user saw:** at each step, what appeared compared with the expected outcome, with evidence such as a screenshot, a response or a log line. Label any suspected cause as a suspicion.
- **Friction points:** each one hit, with evidence, and whether the walkthrough predicted it or it appeared only during the run.
- **Steps:** steps taken vs. the minimum, counting wrong turns, backtracks and retries. If the flow didn't reach the last step, note where it stopped and what was on screen.
- **Time:** start and end time, how long each step made the user wait (page loads, API responses, spinners), and where the time went.
- **Product performance:** latency, errors, timeouts and anything that behaved differently on a second try.
- **Cost:** tool calls, tokens or dollars if you can see them, retries, and any help you needed from a human.

Your own thinking time makes your wall-clock time slower than a real user's. So record the user's time as step count and the product's wait times, not as how long you took. Report only numbers you measured, and label any estimate as one.

## 6. Write a retrospective of the test run

Summarize the run across all flows using the records from step 5. Keep it to data, not a verdict: don't mark anything as passed, failed, good or bad.

- **Run details:** date, product version, environment, number of flows run, and number that stopped before the last step.
- **What happened:** 3-5 factual sentences across all flows.
- **Friction points:** all of them in one list, grouped where several flows hit the same one, with the ones the walkthrough missed called out.
- **Totals:** time, steps and cost for the whole run.
- **Notes for the next run:** setup or test-data problems, and flows that couldn't be run as written.

## Output

Keep each section tight. People will read the friction points and the top five flows closely, so spend most of your effort there.
