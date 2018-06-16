Currently, there are no "permissions" in this plugin. All commands are accessible by the server **op**erators.

Command | Description
-|-
//pos1 | Sets the first vertex of your selection to the block you are standing on.
//pos2 | Sets the second vertex of your selection to the block you are standing on.
//copy | Copies all the blocks in your clipboard into cache relative of the position you stood when you copied the blocks.
//paste | Pastes blocks from your clipboard.
//set \<block\> | Fills your selection with `<block>`.<br>Example:<br>1. `//set stone` (fills selection with stone blocks).
//replace \<find\> \<replace\> | Replaces block `<find>` with block `<replace>`.<br>Example:<br>1. `//replace 1 2` (replaces block ID `1` with block ID `2`).<br>2. `//replace stone dirt` (replaces stone block with dirt block).<br>3. `//replace stone:3 dirt:1` (replaces dorito block with coarse dirt block).
//stack \<amount\> | Pastes blocks in your clipboard `<amount>` times in a linear form in the direction you're facing rounded to 45°.<br>Example:<br>1. `//stack 5` (repeats `//paste` 5 times in a linear form).
//schem list [pattern] | Lists all schematics in the `plugins/WorldStyler/schematics` folder. If the `[pattern]` parameter is given, it lists all schematics matching the shell wildcard `[pattern]`.<br>Example:<br>1. `//schem list`<br>2. `//schem list tower*` (lists all schematics starting with `tower`).
//schem paste \<schematic\> | Pastes the given `<schematic>` relative of the position of the block you are standing on.<br>Example:<br>1. `//schem paste tower` (pastes data from `tower.schematic`).

#### How to format a `<block>` in the commands?
`<block>` can be `5:1` or `stone:2` where `5` is a block ID and `:` symbol separates the block ID from the block metadata and `1` and `2` are block metadatas.