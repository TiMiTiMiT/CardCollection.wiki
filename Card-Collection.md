# Card Collection

## Overwiew
1. [What is the card collection](#What-is-the-card-collection)
2. [Adding cards to the collection](#Adding-cards-to-the-collection)
3. [Remove cards from the collection](#Remove-cards-from-the-collection)
4. [Change the amount of copies of a card in the collection](#Change-the-amount-of-copies-of-a-card-in-the-collection)
5. [Import/Export collection](#Import/Export-collection)
5. [Special Interactions](#Special-Interactions)

## What is the card collection
The card collection allows you to add your cards to keep track of your collection. It will sync with your [deck collection](Deck-Collection) to keep track how many copies you currently use in build decks.

## Adding cards to the collection
- When adding a card to your collection just enter the name and amount of copies you own.
    - Make sure that the name is spelled correctly. When typing a card name, the collection checks by using Scryfall if the card really exists, so no accidental typos sneak into your collection.

### Example Dialog
```cmd
> What is the name of the card you want to add?
Duress
> What is the amount of copies you own?
4
```

## Remove cards from the collection

### Example Dialog
```cmd
> What is the name of the card you want to remove?
Duress
```

## Change the amount of copies of a card in the collection

### Example Dialog `increase` amount
```cmd
> What is the name of the card you want to change the quantity of?
Duress
> do you want to increase or decrease the amount? (i/d)
i
> By what value do you want to increase/decrease the amount?
2
```

### Example Dialog `decrease` amount
```cmd
> What is the name of the card you want to change the quantity of?
Duress
> do you want to increase or decrease the amount? (i/d)
d
> By what value do you want to increase/decrease the amount?
3
```

## Import/Export collection
- You can import and export your collection into a text file. This allows for simple migration of your collection onto a new device.
    - The files will be saved in the collection directory. For information on the collections folder see [Settings](Settings)
    - When exporting the file will be named `Collection_{Game}_Export.txt`
        - {Game} will be e.g. MTG or another game if it is supported.
    - When importing your collection the file with the same name as when exporting will be used.
- The file created when exporting/ used whee importing is a text file. It looks like followed:
    - CARDNAME:QUANTITY
```
Tyvar's Stand:2
Tail Swipe:2
Green Sun's Twilight:1
Arachnoid Adaptation:4
```

### Example `import` your collection
```cmd
> Make sure a txt file to import your collection from is in the collection folder.
> THIS WILL DELETE ALL CURRENT CARDS FROM YOUR COLLECTION!
> For more information check the github wiki.
> Do you want to continue? (y/n)
y
> Importing deck, plese wait...
```

### Example `export` your collection
```cmd
> A txt file with the export will be created in the collections folder.
> Press any key to continue
```

## Special-Interactions

### Adventure Cards
- Adventure Cards contain 2 spells. A permanent (e.g. `Virtue of Persistence`) and a instant/sorcery (e.g. `Locthwain Scorn`).
- When adding a adventure card to your collection, only the name of the permanent is needed.
- Also when searching for the card in your collection, only search for the name of the permanent.
