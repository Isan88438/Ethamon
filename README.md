# Ethamon

# Community Cards

## Creating a card

1. Copy `templates/card-template.html` into the cards folder.
2. Rename it to a unique lowercase filename, for example emberfox.html.
3. Edit the labelled HTML sections directly. No JSON editing is needed.
4. Add your artwork using the instructions in the template's artwork section.
5. Open the card in your browser to preview it.
6. Submit your card to the repository for review.

## Elements

Ethamon has two categories of elements: primary elements and secondary elements.

Primary elements are the core elements of Ethamon. There are five primary elements:

- Nature
- Fire
- Rock
- Water
- Air

Secondary elements are related to primary elements but are treated as distinct elements. Currently, there are two secondary elements:

- Poison — related to Nature.
- Ice — related to Water.

### Element rules

- Every card must have one or two different elements.
- Every ability must have one or two different elements.
- A secondary element counts as its own element, not as its associated primary element.
- Elements influence gameplay through attacks, abilities and effects.
- Future expansions may introduce additional secondary elements.

## Card classification

All Ethamon cards represent creatures. There is no separate card-type field.

### Rarity

- **Base:** Regular cards, the most widely available.
- **Rare:** Harder to obtain than Base cards.
- **Epic:** Significantly harder to obtain than Rare cards.
- **Apex:** The highest rarity, reserved for the rarest and hardest-to-obtain cards.

Rarity describes availability, not automatic battle strength. Exact acquisition odds and distribution are not yet defined.

Other fields are optional unless the template marks them required. Additional lore sections are welcome.

### Evolution stages

- Stage 0 is the starting creature in an evolution line.
- Stage 1 evolves from Stage 0, Stage 2 evolves from Stage 1, and so on, with no fixed maximum stage.
- Stage 0 cards have no predecessor and should omit the Evolves from section.
- Stage 1 or higher cards must list the previous creature, its relative HTML file link, and the evolution requirement.
- When a next-stage creature is known, list it under Evolves into with its relative HTML file link and requirement. Omit this section if no next evolution is defined.
- Both sides of the evolution must state the same requirement. For example, if Greenaria evolves into another creature using a Nature Stone, the next card must say it evolves from Greenaria using a Nature Stone.
- The predecessor and successor must be exactly one stage apart. Repeat the Evolves into entry for branching evolution lines.
- Evolution requirements are not yet standardized; use clear descriptive text.

### Combat stats and labels

Every creature has Health, Speed and Energy stats. Use explicit labels so readers can distinguish card stats and attack details: Health, Speed, Energy, Damage, Energy cost and Effect. Speed is a relative measure of how quickly a creature can move and react; higher values mean faster creatures. There is no fixed maximum Speed value yet.\n\nEnergy is that creature’s battle-long energy supply. It starts the battle with Energy equal to the value printed on its card. Using an attack consumes the listed Energy cost. Energy does not naturally regenerate during a battle; it can only be restored by an ability or effect that explicitly says so. A creature cannot use an attack if it has less Energy remaining than that attack costs. Energy is tracked separately for each creature. For example, `Health: 80`, `Speed: 5`, `Energy: 5`, `Damage: 10` and `Energy cost: 2`.

## Security and compatibility

The card HTML is the source of information. Do not add scripts, external
resources, or executable code. A future importer should extract and validate
supported HTML fields and embedded images without executing submitted HTML.
This is a draft format, not yet a complete battle system. Use original artwork or artwork you have permission
to share.
