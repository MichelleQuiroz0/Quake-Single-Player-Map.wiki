Before creating a grey box of the single-player map, I had to make a couple of test maps to get a feel for how the space would be. These maps measured out the metrics that will be used in the level editor, Trenchbroom. Test maps also help in figuring how enemies behave in various settings and conditions to make use of their attacks and get a better idea of their placements.

# Player Character Metrics

### All metrics are based on Quake units.

**Quake units for narrowest path:**
80 units wide

**Width of standard path:**
144 units wide

**Width of standard doorways:**
64 units wide ( at least for the doorway opening)

**Height and width of standard cover:**

Height: 40-48 quake units

Width:48 units

**How tall a standard jump up is:** 

32 units high

**How far is a standard jump forward:**
160 units long

**How far is a difficult jump forward:**
216 units long

**Height of stair steps:**
8 units high

Steepness of walkable ramp:
48 units steep

**Height of ceilings in a basic hallway/room:**
160 units high

**Height of ceilings in a confined hallway / small room:** 
96 units high

How long is a short hallway / small room: 
480 units long

How long is a long hallway / big room:
Hallway: 720 units long
Room: !200 units long

# Enemy Testing

## Heavy Enemy: Fiend

The enemy has a melee style of combat but can jump pretty far to pounce on the player. In order to accommodate the speed of the monster as well as its leaping ability, it is best to place this enemy type in an open area, or a bigger room.

In a narrow space, it's difficult to maneuver around the Fiend due to its large build and how quick it is to strike at the player. However, that is if the space is empty. If it contains architecture or props of cover, then there will most likely be a chance the monster can get stuck and won't be able to pass through. This could be an interesting method of escape, but it should not be used if in an actual combat sequence as it would ruin the experience.

A second level or a higher level of verticality can help the player take shots above the enemy as they won't be able to jump high enough to reach them. They may not even try to jump at all depending on how high the platform is. Cover height can also be useful as the enemy won't be able to jump over it either if high enough.

## Ranged Enemy: Scrag
This enemy is ranged only, using acidic balls that it shoots at the player. It doesn't care for small spaces or corridors as it would attempt to find any opening to shoot at the player once they are in its range. However, it can get stuck if the space is narrow.

If the player has reached a higher level of verticality, the enemy will fly and follow the player's level and shoot them there. And vice versa if they go down a level. 

If there is a small box of cover that the player can go through, it's easiest to defend against a scrag if there is only one opening. As if the player hides away within the box, the scrag will try to follow them but they will find no way to shoot at the player. With a box of multiple openings, the Scrag will follow the player and use whatever opening that is nearest the player to shoot at them that way. When there is a group of scrags they may each use different openings making it harder for the player to escape or dodge.

Scrags do not shoot at each other. They can however group up in threes to attack the player. They will also surround the player on different sides if one is occupied by another Scrag.

Some cover can hinder the Scrag temporarily if high enough, but the Scrag will try to maneuver through it.

## Melee Enemy: Knight
Knights don't have any other attacks besides rushing towards the player and swinging their sword around. So the Knight needs to get close enough to the player to get a hit in.

Knights can be taken down easily in an open space and a space that has cover that can be in the way of their path. A Player can also easily take down Knights at a higher verticality since they can not jump.

Knights however can easily overwhelm a player in a smaller narrower space. So Knights can be useful in hallways or small rooms with smaller props of cover.

## Swarmer Enemy: Spawn
Spawns are not good at traveling between narrow spaces of architecture or cover. This can be useful in terms of providing a safe space for the player to go through. However, eventually depending on the size of the opening, the Spawn can find a way inside eventually. If space is too narrow the Spawn may move around erratically. Or it can even trap a Spawn.

Spawns are good at jumping at far-away lengths and at jumping atop props. Spawns can jump up nearby architecture to reach a second level that is rather high up in the room. It's best to make some places of cover that contain a room or that are closed off so the Spawn can't slip in. However, there should be some open space and some props for it to jump to accommodate its jumping ability.

Explosive crates are useful in taking down a group of Spawns at once. Spike traps are also useful in whittling down its health.