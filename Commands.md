# Commands
1. Town creation and claiming
2. Town managing
3. Plot creation
4. Plot managing
5. Admin commands

Each `/town` can be substituted with `/t` or `/mytown`
Each `/townadmin` can be substituted with `/ta` or `/mytownadmin`

## Town creation and claiming
**`/town new <name>` with perm `mytown.cmd.outsider.new`**

Creates a new town with the `name` given.
It will give an error if:
 * Name is already in use.
 * Player has reached the maximum amount of towns it can be a resident of.
 * Chunk is already claimed by another town.
 * There is a town in a radius (Default: 5 chunks) with the `nearby` flags set to `false`


