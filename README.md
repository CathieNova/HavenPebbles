<div align="center">

# Haven Pebbles

![Haven Pebbles](https://i.imgur.com/uIMufoH.png)

**Crouch and right-click dirt, grass or netherrack with an empty hand to gather pebbles.**

[Report issues on GitHub](https://github.com/CathieNova/HavenPebbles/issues) · [Ask questions on Discord](https://discord.gg/7SHEy62xxn)

</div>

---

## Features

- Gather pebbles by crouch right-clicking blocks with an empty main hand.
- Craft 4 pebbles in a 2x2 shape into their block.
- Eat pebbles, if you dare. Each one can have its own effects.
- Choose which dimensions, blocks and items are used. Any item can drop from any block.
- Adjust the weight and amount of every drop.
- Turn the gathering sound off, or change its volume with the **Players** sound slider.
- See drop chances and pebble effects in [JEI](https://modrinth.com/mod/jei) (optional).
- Two advancements to discover.

## Default drops

| Pebble | Gathered from | Chance | 4 pebbles craft into |
| --- | --- | --- | --- |
| Stone | Dirt, Grass Block | 34.8% | Cobblestone |
| Andesite | Dirt, Grass Block | 13.0% | Andesite |
| Calcite | Dirt, Grass Block | 8.7% | Calcite |
| Deepslate | Dirt, Grass Block | 8.7% | Cobbled Deepslate |
| Diorite | Dirt, Grass Block | 8.7% | Diorite |
| Dripstone | Dirt, Grass Block | 8.7% | Pointed Dripstone |
| Granite | Dirt, Grass Block | 8.7% | Granite |
| Tuff | Dirt, Grass Block | 8.7% | Tuff |
| Netherrack | Netherrack | 85.7% | Netherrack |
| Basalt | Netherrack | 9.5% | Basalt |
| Blackstone | Netherrack | 4.8% | Blackstone |

By default, dirt and grass blocks work in the Overworld, and netherrack works in the Nether.

## Eating pebbles

| Pebble | Default effect |
| --- | --- |
| Blackstone | Slowness or Mining Fatigue for 30 seconds, 75% chance |
| All others | Slowness and Mining Fatigue for 30 seconds |

## Configuration

| File | Contains |
| --- | --- |
| `havenpebbles-server.toml` | Pebble effects and gathering setups |
| `havenpebbles-client.toml` | Gathering sound toggle |

- Assign each pebble an effect type, or use `"none"` to disable its effects.
- An effect type with `all` gives every listed effect. One with `random` picks a single effect and rolls its chance.
- Add your own `[gathering.name]` sections for new blocks, dimensions or items. Use `*` to allow every dimension.

<details>
<summary>Default server config</summary>

```toml
#Each pebble has its own effect type when consumed.
#Use "none" to disable effects for a pebble.
[pebbleEffects]
    andesite_pebble = "default"
    basalt_pebble = "default"
    blackstone_pebble = "random"
    calcite_pebble = "default"
    deepslate_pebble = "default"
    diorite_pebble = "default"
    dripstone_pebble = "default"
    granite_pebble = "default"
    netherrack_pebble = "default"
    stone_pebble = "default"
    tuff_pebble = "default"

#Each type contains an all or random type and a list of effects.
[pebbleEffectTypes]

    [pebbleEffectTypes.random]
        #Using 'all' will add all effects in the list, using 'random' will randomly give one effect.
        type = "random"
        #Effect format: [effect, durationTicks, amplifier, chancePercent].
        effects = [
            ["minecraft:slowness", 600, 0, 75.0],
            ["minecraft:mining_fatigue", 600, 0, 75.0]
        ]

    [pebbleEffectTypes.default]
        #Using 'all' will add all effects in the list, using 'random' will randomly give one effect.
        type = "all"
        #Effect format: [effect, durationTicks, amplifier].
        effects = [
            ["minecraft:slowness", 600, 0],
            ["minecraft:mining_fatigue", 600, 0]
        ]

[gathering.overworld]
    #Dimension whitelist, supports * for every dimension.
    dimensions = [
        "minecraft:overworld"
    ]
    #Blocks that can be crouch-right-clicked with an empty main hand.
    useBlocks = [
        "minecraft:dirt",
        "minecraft:grass_block"
    ]
    #Output format: [item, weight, count].
    outputs = [
        ["havenpebbles:andesite_pebble", 15, 1],
        ["havenpebbles:calcite_pebble", 10, 1],
        ["havenpebbles:deepslate_pebble", 10, 1],
        ["havenpebbles:diorite_pebble", 10, 1],
        ["havenpebbles:dripstone_pebble", 10, 1],
        ["havenpebbles:granite_pebble", 10, 1],
        ["havenpebbles:tuff_pebble", 10, 1],
        ["havenpebbles:stone_pebble", 40, 1]
    ]

[gathering.nether]
    #Dimension whitelist, supports * for every dimension.
    dimensions = [
        "minecraft:the_nether"
    ]
    #Blocks that can be crouch-right-clicked with an empty main hand.
    useBlocks = [
        "minecraft:netherrack"
    ]
    #Output format: [item, weight, count].
    outputs = [
        ["havenpebbles:netherrack_pebble", 90, 1],
        ["havenpebbles:basalt_pebble", 10, 1],
        ["havenpebbles:blackstone_pebble", 5, 1]
    ]
```

</details>
