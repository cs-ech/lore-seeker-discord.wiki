* Alias: `%random`

The bot replies to this command with a random card from Lore Seeker's database.

If there is any additional text in the command, it will be used as a [query](https://lore-seeker.cards/help/syntax) to filter down the list of cards from which the random card is chosen. For example, `%rand t:artifact` will select a random artifact card.

If the random result is an uncard, the link to the card will be given as normal, but no card embed is shown.

The random sorting feature of the Lore Seeker website (`sort:rand`) has an issue where cards with more printings are more likely to get shuffled to the top of the list (because the website shuffles printings, and then displays a card in the position of its topmost printing). The `%rand` bot command does not have this issue, since the bot shuffles cards, not printings.