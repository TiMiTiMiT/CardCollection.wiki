# Deck Collection

## Overview
1. [What is the deck collection](#What-is-the-deck-collection)
2. [Add deck to your collection](#Add-deck-to-your-collection)
3. [Delete deck from your collection](#Delete-deck-from-your-collection)

## What is the deck collection
Import decks from a text file into your deck collection to keep track of build decks.
When importing a deck, the collection automatically checks if you have enough of the needed cards in your collection.

## Add deck to your collection
1. Create a decklist in the decklist directory. For more information about the directory see [Settings](Settings)
    - The name of the file is the deckname you will need to enter when importing the deck into your collection
    - The file will consist of (short example below):
    - Deck
    - followed by 1 line for each card and the number of copies in the deck
    - Sideboard (optional)
    - repeat like with the deck
```
Deck
1 Duress
3 Mountains
...

Sideboard
4 Thoughtsize
```
2. To add a deck to your collection you will need the quantity of copies of every card in your card collection
3. When adding a deck the `InUse` value of every card will be increased by the amount of copies in the deck.
    - If the difference between the amount of copies `InUse` and the quantity of cards is to low, the deck cant be added

### Example dialog for adding a 60 card deck
```
> Create a txt file in the decklist folder and enter the name if the file. For more information check the github wiki
> Enter the Deck name
dimir_control
> What is the valid format of the deck?
Pioneer
```

### Example for adding a commander deck
```
> Create a txt file in the decklist folder and enter the name if the file. For more information check the github wiki
> Enter the Deck name
esper_precon
> What is the vaild format of the deck?
Commander
> Who is the commander of the deck
Marneus Calgar
```

## Delete deck from your collection
1. When deleting a deck, the `InUse` value of every card in the deck will be decreased for the amount of copies in the deck

### Example for deleting a deck
```
> Enter the name of teh deck you want to delete
dimir_control
> Are you sure you want to delete dimir_control? (y/n)
y
```