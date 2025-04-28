# Locations
To edit the character data, navigate to `src/lib/components/Data` and edit the content of the files accordingly.  

- src/lib/components/Data
```└── Data/
    ├── Biography.svelte
    ├── CharacterInfo.ts 
    ├── FeaturesData.ts
    ├── GalleryData.ts
    ├── InventoryData.ts
    ├── RelationData.ts
    ├── SkillsData.ts 
    ├── StatsData.ts
    ├── SummaryData.ts
    └── Weapons.ts
```

To add, edit or upload image assets, navigate to:
- src/lib/assets/images

# Editing guide
## Biography.svelte
**Path:** `src/lib/components/Data/Biography.svelte`

**Description:** Quite similar to a normal HTML file. Be mindful of the opening and closing of the HTML tags if you're editing directly on GitHub web. There are no warning if you've forgotten one. 

```
<p> <- opening a paragraph tag 
-> closing a paragraph tag </p>
```

![biography](https://github.com/user-attachments/assets/dc08c8aa-69e6-4392-801f-71b6bbb6debb)

## SummaryData.ts
**Path:** ``src/lib/components/Data/SummaryData.ts``

**Description:** JS objects containing the rest of the customisable data in the ``Summary`` tab.

![summarydata](https://github.com/user-attachments/assets/231006f0-3d08-4ccf-bb00-d5c32c5f12e2)

To add more entry in the ``History`` section, you can add more objects into the ``HistoryData`` array. 

Here are some empty objects so you don't have to type it out:

With conviction changes:
```
 {
        entry: ``,
        conviction: ConvictionType.dogmatic,
        convictionChanges: 0
 }
```
Change ``dogmatic`` to ``iconoclast`` or ``heretic`` accordingly.


Without conviction changes:
```
 {
        entry: ``,
 }
```




## CharacterInfo.ts
**Path:** `src/lib/components/Data/CharacterInfo.ts`

**Description:** JS objects containing some character info values as described by the image below.

![characterinfo](https://github.com/user-attachments/assets/04dccf97-6252-4418-9ac4-022b4b0b2eb3)

To edit the character portrait, you can either:
- overwrite ``src/lib/assets/images/portrait cropped.png`` with your character portrait file with the same name.

or
- upload your character portrait to ``src/lib/assets/images``
- change the path from ``../../assets/images/portrait cropped.png`` to ``src/lib/assets/images/[name of the file you've just uploaded]``

## SkillsData.ts 
**Path**: ``src/lib/components/Data/SkillsData.ts``


## StatsData.ts

## Weapons.ts

## GalleryData.ts

## InventoryData.ts

## RelationData.ts

## FeaturesData.ts

