# Deck Collection

## Overview
1. [What is the deck collection](#What-is-the-deck-collection)
2. [Add deck to your collection](#Add-deck-to-your-collection)
3. [Delete deck from your collection](#Delete-deck-from-your-collection)

## What is the deck collection
WIP

## Add deck to your collection

### 60 card deck example
```
> Create a txt file in the Decklist folder and enter the name if the file. For more informationcheck the github wiki
> Enter the Deck name
dimir_control
> What is the vaild format of the deck?
Pioneer
```

### Example where `Format` is `Commander`
```
> Create a txt file in the Decklist folder and enter the name if the file. For more informationcheck the github wiki
> Enter the Deck name
esper_precon
> What is the vaild format of the deck?
Commander
> Who is the commadner of the deck
Marneus Calgar
```

### Notes
1. When importing a deck from a file, the file name must be the deckname.
    - In the examples above it would be `dimir_control.txt` or `esper_precon.txt`
2. The file will consist of (short example below):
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
3. The decklist should be in the `decklist` folder. For mor information on that see [Settings](Settings)
4. Adding a deck to your collection will increase the `InUse` value to track how many cards are in build decks.
    - Not having enough cards in your collection will not allow you to add the deck 

## Delete deck from your collection

### Example deleting a deck
```
> Enter the name of teh deck you want to delete
dimir_control
> Are you sure you want to delete dimir_control? (y/n)
y
```

Notes:
1. Deleting a deck will remove the copies from the `InUse` value