**Onion** is a food item that is also used to plant onion crops, like a vanilla carrot or potato. Onion crops are planted on farmland and grow more onion.

<table>
<tr><th colspan="2">Onion</th></tr>
<tr><td></td><td align="center"><img src="https://raw.githubusercontent.com/jaubertt/Tasty_Vanilla/26.2/src/main/resources/assets/tastyvanilla/textures/item/onion.png" width="64" alt="Onion" title="tastyvanilla:onion"><br><b>Onion</b></td></tr>
<tr><th align="left">Rarity</th><td>Common</td></tr>
<tr><th align="left">Hunger</th><td>3 <img src="https://raw.githubusercontent.com/wiki/jaubertt/Tasty_Vanilla/images/food_full.png" width="18" alt=""><img src="https://raw.githubusercontent.com/wiki/jaubertt/Tasty_Vanilla/images/food_half.png" width="18" alt=""></td></tr>
<tr><th align="left">Saturation</th><td>3.6 <img src="https://raw.githubusercontent.com/wiki/jaubertt/Tasty_Vanilla/images/food_full.png" width="18" alt=""><img src="https://raw.githubusercontent.com/wiki/jaubertt/Tasty_Vanilla/images/food_full.png" width="18" alt=""></td></tr>
<tr><th align="left">Consumption time</th><td>32 game ticks (1.6 seconds)</td></tr>
<tr><th align="left">Status effects</th><td>None</td></tr>
<tr><th align="left">Always consumable</th><td>No</td></tr>
<tr><th align="left">Stackable</th><td>Yes (64)</td></tr>
</table>

## Obtaining

### Breaking

| Growth stage | Default | Fortune I | Fortune II | Fortune III |
| :--- | :---: | :---: | :---: | :---: |
| Fully grown | 2-5 Onion | 2-6 Onion | 2-7 Onion | 2-8 Onion |
| Younger | 1 Onion | 1 Onion | 1 Onion | 1 Onion |

### Generated loot

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Item | Structure | Container | Quantity | Chance |
| :---: | :--- | :--- | :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/jaubertt/Tasty_Vanilla/26.2/src/main/resources/assets/tastyvanilla/textures/item/onion.png" width="32" alt="Onion" title="tastyvanilla:onion"> | **Onion** | Taiga village | House chest | 1-7 | 49.0% |
| <img src="https://raw.githubusercontent.com/jaubertt/Tasty_Vanilla/26.2/src/main/resources/assets/tastyvanilla/textures/item/onion.png" width="32" alt="Onion" title="tastyvanilla:onion"> | **Onion** | Shipwreck | Supply chest | 2-8 | 25.7% |

Chance is the chance of finding at least one in a newly generated chest.

### Trading

The Wandering Trader can sell it as one of his common trades.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Item | Price | Quantity | Trades in stock |
| :---: | :--- | :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/jaubertt/Tasty_Vanilla/26.2/src/main/resources/assets/tastyvanilla/textures/item/onion.png" width="32" alt="Onion" title="tastyvanilla:onion"> | **Onion** | 1 Emerald | 1 | 12 |

## Usage

### Farming

Onion can be planted on farmland. The crop grows through 8 stages, like wheat or carrots, and Bone Meal makes it grow faster. Breaking the crop before it is fully grown gives back the Onion.

### Food

Eating **Onion** restores 3 hunger and 3.6 saturation.

### Crafting ingredient

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Name | Ingredients | Station |
| :---: | :--- | :--- | :--- |
| <img src="https://raw.githubusercontent.com/jaubertt/Tasty_Vanilla/26.2/src/main/resources/assets/tastyvanilla/textures/item/food_onion_ring.png" width="32" alt="Onion Rings" title="tastyvanilla:food_onion_ring"> | **[Onion Rings](Onion-Rings)** | Any Egg + [Onion](Onion) + [Flour](Flour) | Crafting |
| <img src="https://raw.githubusercontent.com/jaubertt/Tasty_Vanilla/26.2/src/main/resources/assets/tastyvanilla/textures/item/food_onion_soup.png" width="32" alt="Onion Soup" title="tastyvanilla:food_onion_soup"> | **[Onion Soup](Onion-Soup)** | Bowl + [Onion](Onion) + [Butter](Butter) + [Salt](Salt) | Crafting |

### Villagers

Villagers count Onion as food, worth 1 point like a carrot or potato, so they can share it and breed. Farmer villagers plant Onion on farmland and harvest the grown crops.

### Composting

Placing Onion into a composter has a 65% chance of raising the compost level by 1.

### Trading

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Villager | Villager wants | Player receives | Trades in stock | Villager experience | Price multiplier |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/jaubertt/Tasty_Vanilla/26.2/src/main/resources/assets/tastyvanilla/textures/item/onion.png" width="32" alt="Onion" title="tastyvanilla:onion"> | Farmer (Novice) | 20 Onion | 1 Emerald | 16 | 2 | 0.05 |

## Seasons

With [Serene Seasons](https://modrinth.com/mod/serene-seasons) installed, the onion crop is set to grow in these seasons, the ones it grows in real life:

| Spring | Summer | Autumn | Winter |
| :---: | :---: | :---: | :---: |
| Yes | Yes | Yes | No |

Out of season it grows according to Serene Seasons' own settings. Without Serene Seasons it grows all year.

## Data values

### ID

| Name | Identifier | Form | Translation key | Tags |
| :--- | :--- | :--- | :--- | :--- |
| **Onion** | `tastyvanilla:onion` | Item | `item.tastyvanilla.onion` | `#minecraft:villager_picks_up`<br>`#minecraft:villager_plantable_seeds`<br>`#sereneseasons:autumn_crops`<br>`#sereneseasons:spring_crops`<br>`#sereneseasons:summer_crops` |
| **Onion Crop** | `tastyvanilla:onion_crop` | Block | `block.tastyvanilla.onion_crop` | `#minecraft:crops`<br>`#minecraft:maintains_farmland`<br>`#sereneseasons:autumn_crops`<br>`#sereneseasons:spring_crops`<br>`#sereneseasons:summer_crops` |

### Block states

| Name | Default value | Allowed values | Description |
| :--- | :--- | :--- | :--- |
| age | 0 | 0 to 7 | The growth stage. 7 is fully grown. |

## Navigation

**Crops:** [Cabbage](Cabbage) · [Chili](Chili) · [Eggplant](Eggplant) · [Garlic](Garlic) · [Lettuce](Lettuce) · [Onion](Onion) · [Sweet Potato](Sweet-Potato) · [Tomato](Tomato)
