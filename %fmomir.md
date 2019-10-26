This command can be used to get a random creature card, for formats like [Momir Basic](https://mtg.gamepedia.com/Momir). The card can be official or custom.

The command must be called with a number after it, which will be the converted mana cost of the generated card. For example, `%fmomir 7` will generate a random creature card with converted mana cost 7.

If there are no creature cards with the given CMC, the bot will reply with “no cards found”.

Optionally, a [query](https://lore-seeker.cards/help/syntax) can be added after the CMC to restrict the card pool from which the random creature is chosen. For example, `%fmomir 1 is:dfc` will generate a (front face of a) double-faced creature card with CMC 1.