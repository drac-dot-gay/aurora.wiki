# Points

Points are locations that can be used by Agents to run effects from.

Points are specified by ID and can also be stored in groups to recall them using names instead.

If a group becomes empty it only cease to exist after a refresh.

## Commands

### `/points`

The `/points` command is the base for all point operations.

Without any parameters will give you a list of all existing points, groups and points in those groups.

### `/points add`

Will place a point with a new ID on the location of the player that runs the command.

To specify specific coordinates use `/points add <X> <Y> <Z>` (These coordinates are NOT in block spaces, so rounded coordinates will place points in the -X -Y -Z corner of a block)

Any extra parameters added to the command will be treated as groups to add the new point to. If a group with the specified name does not exist it will be created.

### `/points remove`

Deletes points by passing it point IDs or group names. When passing group names every single point in that group will be deleted.

### `/points refresh`

Reloads the points from disk and gets rid of empty groups.

## Points file

The `points.csv` file contains all points and their groups.

Each line is one point, the point ID is derived from which line the point is on.

The structure for a point line is `World,X,Y,Z,[Optional group names]`.

Empty lines are kept to keep IDs consistent, if a new point is created it will try to fill an empty line before making a new one.

# Regions

Regions are areas that can be used by Agents to run effects in / from.

The region system allows Agents to do collision checks and point distributions.

Regions are specified by name.

## Commands

### `/regions`

The `/regions` command is the base for all point operations.

Without any parameters lists all regions, the world they exist in and their type.

### `/regions add`

Adds new regions. This command will look different for each type of region that's available, look up specific documentation on the region type you're using.

Usage is `/regions add <Region name> <Region type> [Paramaters for specified region type]`.

### `/regions remove`

Deletes regions by passing it names.

### `/regions check`

Runs collision check with command senders position against specified regions.

If no regions are specified every region is checked and only ones that detect a collision are listed.

### `/regions distribute`

Allows you to test out distribution algorhithms with regions.

Usage is `/regions distribute <Region> <Distributor> [Parameters for specified distributor]`

Parameters will be different depending on the specified distributor, look up specific documentation on the distributor you're using.

## Regions file

The `Regions.json` file contains all regions.

The root is a json array, with objects that represent the regions.

Every region has `id`, `RegionType` and `world` fields, depending on the region type it may contain more information.