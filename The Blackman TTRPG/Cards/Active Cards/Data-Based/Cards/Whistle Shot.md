---
tags: ability
identifier:
affects: Self
range: 6 Hexes
cost: 1
image:
pgRef: PG Ref.
variants:
  - type: Default
    description: "Shoot your bow with grand precision. The target rolls against the user's Weapon Skill Max. On a success, the user rolls the Weapon's Base Damage + their Weapon Skill Dice."
  - type: Enhanced
    description: "Shoot your bow with grand precision. The target rolls against the user's Weapon Skill Max. On a success, the user rolls the Weapon's Base Damage + their Weapon Skill Dice and applies [E. Unbalanced]."
---

```datacorejsx
const { AbilityCards, fromPage } = await dc.require("The Blackman TTRPG/components/AbilityCard.jsx");

return function View() {
  const page = dc.useCurrentFile();
  return <AbilityCards cards={fromPage(page)} />;
};
```
