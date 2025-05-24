# Card Collection

## Overwiew
1. [What is the card collection](#What-is-the-card-collection)
2. [Adding cards to the collection](#Adding-cards-to-the-collection)
3. [Remove cards from the collection](#Remove-cards-from-the-collection)
4. [Change the amount of copies of a card in the collection](#Change-the-amount-of-copies-of-a-card-in-the-collection)
5. [Import/Export collection](#Import/Export-collection)

## What is the card collection
wip

## Adding cards to the collection
### Example Dialog
```cmd
> What is the name of the card you want to add?
Duress
> What is the amount of copies you own?
4
```
### Notes
1. The cardname must be written correct and exist in the scryfall database
2. When adding adventurecards, the name in the collection will only be the creature name and not include the adventure spell 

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

### Example `import` Dialog
```cmd
> Make sure a txt file to import your collection from is in the collection folder.
> THIS WILL DELETE ALL CURRENT CARDS FROM YOUR COLLECTION!
> For more information check the github wiki.
> Do you want to continue? (y/n)
y
> Importing deck, plese wait...
```

### Example `export` Dialog
```cmd
> A txt file with the export will be created in the collections folder.
> Press any key to continue
```

### Notes
- For information on the collections folder check [Settings](Settings)
- The file created when exportinmg/ used whe importing is a txt file. It looks like followes:
    - CARDNAME:QUANTITY
```
Tyvar's Stand:2
Tail Swipe:2
Green Sun's Twilight:1
Arachnoid Adaptation:4
```