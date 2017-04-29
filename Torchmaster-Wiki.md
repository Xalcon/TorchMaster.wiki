Welcome to the TorchMaster wiki!

## Using the (re-)light mechanic for unlit torches
As of version 1.3 (not yet released), torchmaster includes a burned out torch: the **Unlit Mega Torch**. This Torch has no crafting recipe by default, since it is considered an Adventure Map / Modpack feature.
Adding a crafting recipe is easily done through craft tweaker, though.

To light the Torch, Torchmaster supports any (and multiple) item(s) to be used as a lighter for an unlit torch.
Those items need to be configured in the config using the registryname of the item. By default, the minecraft flint and steel can be used to light the torch.

### Item use mechanic
When using the item, the torch will check if its a valid lighter. Afterwards, it will damage the item - if possible. If its a non-damagable item (like a diamond, etc), it will reduce the itemstack by one.

If you want more control over the damage done to the item or the amount of items needed to light the torch, torchmaster
supports the use of a special NBT tag compound, called "tm:lighter". This NBT compound currently has only one subTag: *amount*. You can set amount to an integer and it will then damage the item or reduce the itemstack accordingly.
Here is a crafttweaker example on how to create a lighter item, that uses the minecraft lighter but only has 5 uses.
> Note: minecrafts *flint and steel* has a durability of 65. Damaging it 4 times by 15 will reduce it to 5 damage.
> This means, the last action will effectivly only have 5 durability to light the torch. The last 5 durability will reduce the success of lighting the torch to 33%! (5 / 15: 0.33)
```
val lighter = <minecraft:flint_and_steel>.withTag({"tm:lighter": {"amount": 15}};
# now create the recipe with the lighter item
recipes.addShaped(lighter , [[minecraft:flint, minecraft:iron_ingot], [minecraft:flint, minecraft:iron_ingot]]);
```

You dont have to use crafttweaker to create the item with custom nbt. Vanilla Minecraft supports give commands with nbt too.