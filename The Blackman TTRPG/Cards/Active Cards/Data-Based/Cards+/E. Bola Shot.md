---
tags: ability
identifier:
affects: Self
range: Self
cost: 1
image:
pgRef: PG Ref.
variants:
  - type: Enhanced
    description: "Throw your bolas, aiming to entangle the target. The target rolls against the user's Bola Skill Max. On a success, the user has the condition: E. [Grappled] (Strength)."
---

```datacorejsx
const { AbilityCards, fromPage } = await dc.require("The Blackman TTRPG/components/AbilityCard.jsx");

return function View() {
  const page = dc.useCurrentFile();
  return <AbilityCards cards={fromPage(page)} />;
};
```
