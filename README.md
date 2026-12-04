# Audit a country list before building trivia clues

[Krillion Country](https://krillioncountry.org/) uses a fixed game list and records the [UN M49 classification](https://unstats.un.org/unsd/methodology/m49/) it uses for region clues. A classification table can contain areas outside the chosen game scope. Treat the list of eligible identifiers as a separate input, then classify the entries you kept.

## Check the scope before checking answers

1. Save the source URL and date alongside the source snapshot. Keep a stable ISO3 identifier with each game entry, even if the source name changes.
2. Filter the source to the project's approved identifiers. Assert that each approved ID appears exactly once and that no other IDs survive.
3. Compare the regional counts against a reviewed version. Set membership and regional counts catch different failures, so check both.

The reviewed first game bank uses these counts. The following Node.js snippet checks the total and provides a reference point for a data review. It does not infer eligibility from the M49 table.

```js
import assert from 'node:assert/strict';

const reviewedCounts = {
  Africa: 54,
  Americas: 35,
  Asia: 48,
  Europe: 44,
  Oceania: 14,
};

assert.equal(Object.values(reviewedCounts).reduce((sum, count) => sum + count, 0), 195);
```

## Review one mixed clue by hand

For a region-and-letter clue, take the intersection of the reviewed region list and the list of matching game display names. Check that you can explain why a country in the right region but with the wrong ending is excluded. Repeat with a country whose ending fits but whose region does not. Document any intended changes to that result before publishing a new question-bank version.
