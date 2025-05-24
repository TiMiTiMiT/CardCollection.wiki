# Deck Collection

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

## Delete deck from your collection