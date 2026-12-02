# OSEUI

Layout values for **OSE internal test builds**.

This repo exists so the Scores layout can be adjusted without reinstalling the
app while its UI is being settled. It holds numbers — gaps, sizes, how many
buttons sit in a row — and nothing else. No source code, no keys, no user data.

## How it is used

`scores-layout.json` is read by internal-testing builds only. The public app on
the App Store and Google Play **does not contain the code that reads this file**:
it is compiled out, not merely switched off, so the released app never asks for
it and behaves exactly as it was built.

## Keys

A key is plain dotted text, e.g. `pane.strip.h`. It can be narrowed, and the
most specific match wins:

| Prefix | Applies to |
|---|---|
| `ios.` / `android.` | one platform |
| `compact.` | window under 600dp wide — phones, a folded Fold |
| `medium.` | 600–840dp — an opened Fold, small tablets |
| `expanded.` | over 840dp — tablets, iPad, Samsung DeX on a monitor |
| `port.` / `land.` | portrait or landscape |

They combine, most specific first: `ios.expanded.land.pane.strip.h`.

Buckets are measured from the **current window**, not the device, so a Fold
opening or a DeX window being dragged moves between them as it happens.

## Safety

An empty file, a missing file, a malformed file or no internet all leave the
layout exactly as the build shipped it. Clearing a key restores its built-in
value on the next read. There is no state to get stuck in.

## Lifetime

Temporary. When the Scores UI is agreed, the final numbers are written into the
app's source, this mechanism is deleted, and this repo can be archived.
