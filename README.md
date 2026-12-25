# Ethamon

# Community Cards

## Creating a card

1. Copy card-template.html into the cards folder.
2. Rename it to a unique lowercase filename, for example emberfox.html.
3. Edit the JSON card-data section and the visible HTML sections.
4. Convert your artwork to a PNG or JPEG data URL and replace the placeholder image src.
5. Open the card in your browser to preview it.
6. Submit your card to the repository for review.

## Official elements

fire, water, nature, earth, electric, ice, wind, metal, light, dark,
mind, spirit, neutral.

Cards may use more than one element. Other fields are optional unless
the template marks them required. Additional lore sections are welcome.

## Security and compatibility

The JSON is the intended machine-readable data. Visible HTML must be
kept in sync manually until an editor or importer is developed. Do not
add scripts, external resources, or arbitrary executable code to cards.
A future importer should validate the JSON and embedded image separately
rather than executing submitted HTML. This is a draft format, not yet a
complete battle system. Use original artwork or artwork you have permission
to share.
