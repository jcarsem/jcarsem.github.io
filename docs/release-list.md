# releases.html: purpose and intent

**Recorded 2026-12-11, at Selasie's instruction ("document this intent").**

## What the page is

A single-purpose page. It asks one question: do you want to be told when NUNYA's
first model is released? It collects an email address, an optional name, and a
one-tap answer to what the person is interested in.

## Why it exists

The first model does not exist yet. Training waits on GPU hardware, and no release
date is set. This page tests whether anyone wants the thing before it is built, and
it keeps the answer.

Three outcomes it serves, in order:

1. **A warm audience on release day.** People who asked to be told are told once,
   directly, instead of hoping an algorithm shows them a post.
2. **Evidence of demand.** A count of signups is something to show an investor, a
   partner, or the person asking "who is waiting for this?".
3. **The list belongs to NUNYA.** The addresses live in a sheet we control, not in a
   social platform's follower graph.

## What the page promises

One email, on the day the first model lands, with the model card and the evaluation.
Nothing else. No newsletter, no drip sequence, no marketing.

The promise is the product. If we break it, the list is worth nothing.

## How it works

- The form is native HTML on the page, styled with the site's own classes, not an
  embedded Google Form.
- It posts straight to the Google Form's `formResponse` endpoint through a hidden
  iframe, so the visitor never leaves the page. Responses land in the form's sheet.
- Field mapping: email `entry.142558085`, name `entry.1599676556`, interest
  `entry.2137494234`.
- The option values sent to Google stay as the original labels (`The models`,
  `Research notes`, `Using it in my work`, `Just curious`) even where the visible
  text is title-cased.
- After submitting, the page confirms in place. There is no second page.

## What it is not

- Not a newsletter signup.
- Not a product waitlist with a position or an invite.
- Not a promise of a date. The page says there is no date.

## How success is measured

Number of confirmed responses in the Google Form sheet, and the spread across the
interest options. Nothing else. Vanity traffic does not count.

## What must happen on release day

Export the sheet and send one email. That is the whole obligation. Until then the
list is a promise being kept in advance.

## Open items

- Test rows created during the build are still in the sheet and should be deleted.
- The interest question is not required, so responses can arrive without it. Decide
  whether to require it or drop it.
- No welcome email is sent on signup. That is deliberate, and stays that way unless
  the promise above is changed first.

---

## Change of purpose, 2026-12-13

At Selasie's instruction the page is now a progress page first and a signup second. It states the
current hardware constraint, the two systems built while training waits, and the four remaining
stages with no promised date. The signup form and its one-email promise are unchanged and sit last.
The sections above describe the original single-purpose page and remain the record of that intent.

