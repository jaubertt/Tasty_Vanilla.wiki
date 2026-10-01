Tasty Vanilla uses **tags** to plug its items and blocks into vanilla mechanics and into other mods. This page lists every tag the mod adds entries to, for modpack and data pack makers. You can find the files in the repository, under [generated/data](https://github.com/jaubertt/Tasty_Vanilla/tree/26.2/src/main/generated/data) and [resources/data](https://github.com/jaubertt/Tasty_Vanilla/tree/26.2/src/main/resources/data).

## Item tags

| Tag | Tasty Vanilla entries | What it does |
|---|---|---|
| `c:buckets/milk` | Goat Milk Bucket | Milk buckets. Butter accepts any of them. |
| `c:foods/cooked_meat` | Bear Steak, Camel Steak, Horse Steak, Sniffer Roast, Cooked Goat Chop, Cooked Llama Chop, Wolf Steak, Cooked Fox, Cooked Parrot, Cooked Frog Legs, Cooked Turtle, Cooked Dolphin, Cooked Squid, Cooked Axolotl, Cooked Armadillo, Cooked Nautilus, Ravager Steak | Cooked meats. The Wrap, Chili Stew and Meat Pie accept any of them. |
| `minecraft:chicken_food` | Chili Seeds, Tomato Seeds, Lettuce Seeds | Chickens are bred and lured with these. |
| `minecraft:cow_food` | Lettuce | Cows are bred and lured with these. |
| `minecraft:fox_food` | Blueberries, Gooseberries, Blackberries, Elderberries, Goji Berries, Raspberries, Strawberry, White Currants | Foxes are bred with these. |
| `minecraft:goat_food` | Lettuce | Goats are fed and lured with these. |
| `minecraft:meat` | Raw Bear, Raw Camel, Raw Horse, Raw Sniffer, Raw Goat Chop, Raw Llama Chop, Raw Wolf, Raw Fox, Raw Parrot, Frog Legs, Raw Turtle, Raw Dolphin, Raw Squid, Raw Axolotl, Raw Armadillo, Raw Nautilus, Raw Ravager, Bear Steak, Camel Steak, Horse Steak, Sniffer Roast, Cooked Goat Chop, Cooked Llama Chop, Wolf Steak, Cooked Fox, Cooked Parrot, Cooked Frog Legs, Cooked Turtle, Cooked Dolphin, Cooked Squid, Cooked Axolotl, Cooked Armadillo, Cooked Nautilus, Ravager Steak | Meat. Wolves accept anything in it. |
| `minecraft:parrot_food` | Chili Seeds, Tomato Seeds, Lettuce Seeds | Parrots are tamed with these. |
| `minecraft:parrot_poisonous_food` | Apple Cookie, Carrot Cookie, Glow Berry Cookie, Oatmeal Cookie, Honey Cookie, Pumpkin Cookie, Poppy Seed Cookie, Spider Eye Cookie, Sunflower Seed Cookie, Sweet Berry Cookie, Sugar Cookie | Poisonous to parrots. |
| `minecraft:pig_food` | Cabbage, Eggplant, Sweet Potato | Pigs are bred and lured with these. |
| `minecraft:rabbit_food` | Tomato, Lettuce, Cabbage | Rabbits are bred and lured with these. |
| `minecraft:sheep_food` | Lettuce | Sheep are bred and lured with these. |
| `minecraft:villager_picks_up` | Chili, Chili Seeds, Tomato, Tomato Seeds, Lettuce, Lettuce Seeds, Cabbage, Eggplant, Garlic, Onion, Sweet Potato | Villagers pick these up. |
| `minecraft:villager_plantable_seeds` | Chili Seeds, Tomato Seeds, Lettuce Seeds, Cabbage, Eggplant, Garlic, Onion, Sweet Potato | Farmer villagers plant these. |

## Block tags

| Tag | Tasty Vanilla entries | What it does |
|---|---|---|
| `minecraft:bee_growables` | Blackberry Bush, Blueberry Bush, Elderberry Bush, Goji Berry Bush, Gooseberry Bush, Raspberry Bush, Strawberry Bush, White Currant Bush | Bees help these grow. |
| `minecraft:crops` | Cabbage Crop, Chili Crop, Eggplant Crop, Garlic Crop, Lettuce Crop, Onion Crop, Sweet Potato Crop, Tomato Crop | Vanilla's list of crop blocks. |
| `minecraft:fall_damage_resetting` | Blackberry Bush, Blueberry Bush, Elderberry Bush, Goji Berry Bush, Gooseberry Bush, Raspberry Bush, Strawberry Bush, White Currant Bush | Landing in these resets fall damage, like Sweet Berry bushes. |
| `minecraft:happy_ghast_avoids` | Blackberry Bush, Blueberry Bush, Elderberry Bush, Goji Berry Bush, Gooseberry Bush, Raspberry Bush, Strawberry Bush, White Currant Bush | Happy Ghasts avoid these. |
| `minecraft:maintains_farmland` | Cabbage Crop, Chili Crop, Eggplant Crop, Garlic Crop, Lettuce Crop, Onion Crop, Sweet Potato Crop, Tomato Crop | Farmland with these planted on it doesn't dry out into dirt. |
| `minecraft:mineable/pickaxe` | Block of Salt, Block of Sugar | Mined fastest with a pickaxe. |
| `minecraft:prevent_mob_spawning_inside` | Blackberry Bush, Blueberry Bush, Elderberry Bush, Goji Berry Bush, Gooseberry Bush, Raspberry Bush, Strawberry Bush, White Currant Bush | Mobs can't spawn inside these. |

## Villager trade tags

The new trades are added to vanilla's `minecraft:<profession>/level_<n>` villager trade tags and to `minecraft:wandering_trader/common`. A data pack can remove them from those tags. See [[Villager Trades|Villager-Trades]].

## Serene Seasons tags

Crops, bushes and their items are added to Serene Seasons' `sereneseasons:spring_crops`, `summer_crops`, `autumn_crops` and `winter_crops` block and item tags. See [[Compatibility|Compatibility]].
