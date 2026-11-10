---
tags: ability
identifier: dress_wounds
affects: 1 Target
range: Close
image:
pgRef: PG Ref.
variants:
  - type: Default
    description: "You begin dressing a target's wounds. Roll 1d4 and heal the target that much harm. This stabilizes dying targets at the cost of needing the targets VIT RL turns of consecutive use."
---

```datacorejsx
const { AbilityCards, fromPage } = await dc.require("The Blackman TTRPG/components/AbilityCard.jsx");

return function View() {
  const page = dc.useCurrentFile();
  return <AbilityCards cards={fromPage(page)} />;
};
```
