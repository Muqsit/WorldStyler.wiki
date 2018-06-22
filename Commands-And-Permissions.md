All commands are accessible by the server **op**erators by default and players with the permission `worldstyler`.

Command | Permission | Description
-|-|-
//pos1 | worldstyler.selection | Sets the first vertex of your selection to the block you are standing on.
//pos2 | worldstyler.selection | Sets the second vertex of your selection to the block you are standing on.
//copy | worldstyler.copy | Copies all the blocks in your clipboard into cache relative of the position you stood when you copied the blocks.
//paste | worldstyler.paste | Pastes blocks from your clipboard.
//set \<block\> | worldstyler.set | Fills your selection with `<block>`.<br>Example:<br>1. `//set stone` (fills selection with stone blocks).
//replace \<find\> \<replace\> | worldstyler.replace | Replaces block `<find>` with block `<replace>`.<br>Example:<br>1. `//replace 1 2` (replaces block ID `1` with block ID `2`).<br>2. `//replace stone dirt` (replaces stone block with dirt block).<br>3. `//replace stone:3 dirt:1` (replaces dorito block with coarse dirt block).
//stack \<amount\> | worldstyler.stack | Pastes blocks in your clipboard `<amount>` times in a linear form in the direction you're facing rounded to 45°.<br>Example:<br>1. `//stack 5` (repeats `//paste` 5 times in a linear form).
//schem list [pattern] | worldstyler.schem | Lists all schematics in the `plugins/WorldStyler/schematics` folder. If the `[pattern]` parameter is given, it lists all schematics matching the shell wildcard `[pattern]`.<br>Example:<br>1. `//schem list`<br>2. `//schem list tower*` (lists all schematics starting with `tower`).
//schem paste \<schematic\> | worldstyler.schem | Pastes the given `<schematic>` relative of the position of the block you are standing on.<br>Example:<br>1. `//schem paste tower` (pastes data from `tower.schematic`).

#### How to format a `<block>` in the commands?
`<block>` can be `5:1` or `stone:2` where `5` is a block ID and `:` symbol separates the block ID from the block metadata and `1` and `2` are block metadatas.

#### Asynchronous execution
Asynchronization lets WorldStyler run the CPU-intensive parts in the background so your server can still respond to players while you're world-editing large areas.
You can enable asynchronization by default by changing the value of `use-async-tasks` in the config to `true`. Alternatively, you can specify the `--async` flag in your commands.<br>
For example, these commands will execute `//set` asynchronously regardless of the value of `use-async-tasks`:
* `//set stone --async`
* `//set stone --async=true`
* `//set stone --async=1`

And these commands will execute `//set` synchronously, again regardless of the value of `use-async-tasks`:
* `//set stone --async=0`
* `//set stone --async=false`

Specifying an invalid value for `--async` such as `--async=steve` will treat the value of `steve` as `false`.

**The position of command flags doesn't matter. `//set --async=true stone` is the same as `//set stone --async=true`**