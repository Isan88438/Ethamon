# Ethamon

# Community Cards

## Creating a card

1. Copy `templates/card-template.html` into the cards folder.
2. Rename it to a unique lowercase filename, for example emberfox.html.
3. Edit the labelled HTML sections directly. No JSON editing is needed.
4. Convert your artwork to a PNG or JPEG data URL and replace the placeholder image src.
5. Open the card in your browser to preview it.
6. Submit your card to the repository for review.

## Adding artwork

1. Save your artwork as a PNG or JPEG image. A 4:3 image fits the card artwork area best. Use original artwork or artwork you have permission to share.
2. Open an image-to-Base64 converter and select your image. Copy the complete **data URL**, not just the Base64 characters. It should start with `data:image/png;base64,` or `data:image/jpeg;base64,`.
3. Open your card HTML file in a text editor and find the `<img class="art"` tag.
4. Replace everything between the quotes of `src="..."` with the complete data URL. Keep the quotes and do not add spaces or line breaks.
5. Change the `alt` text to describe your artwork. Save the file and reopen it in your browser to check the image.

The image is embedded in the HTML, so the finished card can be opened offline without a separate image file. Keep your original image as a backup. If the artwork does not appear, check that you copied the full data URL and kept both quotation marks.

## Official elements

Foundational elements: Fire, Water, Nature, Rock and Air.

- Every card must have exactly one or two different official elements.
- Future expansions may introduce additional elements.
- Elements influence gameplay through attacks, abilities and effects.
- Dual-element cards can combine the gameplay identities of both elements.
- Ethamon has no universal elemental weaknesses or resistances.
- Initial design identities (guidelines, not strict restrictions): Fire focuses on aggression and burning; Water on healing and adaptability; Nature on regeneration and growth; Rock on defence and endurance; Air on speed and movement.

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
- Each card must list its stage and what it evolves from. Stage 0 cards list `None`.
- For evolved cards, include the previous creature's name and its HTML file path relative to the current card, for example `<a href="./emberfox.html">Emberfox</a>`.
- The linked card must be exactly one stage lower. Multiple evolution branches are allowed.

## Security and compatibility

The card HTML is the source of information. Do not add scripts, external
resources, or executable code. A future importer should extract and validate
supported HTML fields and embedded images without executing submitted HTML.
This is a draft format, not yet a complete battle system. Use original artwork or artwork you have permission
to share.
