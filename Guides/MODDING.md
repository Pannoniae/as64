# Making your mod work in Enhanced, and keeping it working on the original game

AS64 has two modes. **Classic** plays the game's own rules with ordinary mods. **Enhanced** adds AS64+, AS64's
gameplay changes (better aiming, grenades that collide with things, and more), and plays mods made for it.

You do not need a second mod to support Enhanced. Put an `as64/` folder inside your mod. The original game never
looks into it, so players on the original game keep playing your mod as before, and AS64 plays your mod in Enhanced
with the files in `as64/` on top of it.

## The folder

```
mods/your_mod/
  mod.info              as before: MinGameVersion "3.262", MaxGameVersion "3.262"
  resource/ ...         as before: what the original game plays
  resource.pak, 1.pat, localization/ ...    as before
  as64/
    mod.info            only MinGameVersion is read; write "3.301"
    resource/ ...       the files that differ in Enhanced
    resource.pak        (optional) the same as a pack
    localization/ ...   (optional) texts that differ in Enhanced
```

`as64/mod.info`:

```
{Mod
	{Name "Your mod (Enhanced)"}
	{MinGameVersion "3.301"}
}
```

The name, the description, the requirements and the Workshop id are taken from your root `mod.info`. Only
`MinGameVersion` is read from this one. Write `3.301`: every AS64 release so far has this version, whatever its release
number (1.2.x, 1.3.x). A lower number leaves the mod in Classic (`game.log` says so), and a higher one disables the mod
in every AS64. The number therefore cannot ask for a certain release: when your Enhanced version needs one, name it in
the mod's description.

## What you put in `as64/`

Only the files that differ. In Enhanced, AS64 loads the game, then AS64+, then your mod's root, then your `as64/` over
it. Every file of your root that `as64/` does not replace is still used.

- **AS64+'s rules**: AS64+ turns on a list of features (`features` in the console lists them all with what each one
  does). To change one for your mod, add `as64/resource/set/features.set` with only the lines you change:

  ```
  {features
  	{infantryAimLead 0}
  }
  ```

  Features you do not list keep AS64+'s value. Classic and the original game never read a features file, so it would
  work in your root as well, but `as64/` is where it belongs.
- **AS64+'s own data files**: AS64+ changes a few data files (for example `entity/humanskin/human/human.mdl` and
  `properties/human.ext`, the turning speeds that go with the new aiming). Your mod is loaded after AS64+, so if your
  root has its own copy of such a file, yours wins in Enhanced. If you want AS64+'s change as well, merge it into a
  copy in `as64/`.
- **Removing a file in Enhanced is not possible**: `as64/` cannot have its own `N.pat` patches (they are not read),
  so it can only replace files, not delete them. Replace the file with a harmless version instead.

## Keys only AS64 knows: cubic blasts, and penetration apart from damage

These work in Classic and in Enhanced. Without them everything plays by the original rules. The original game and older
versions of AS64 stop with an error on a key they do not know, so a mod that must keep running there puts the changed
files in `as64/`.

**A blast that falls with the cube of the distance**, in place of `energy`:

```
{damage blastwave
	{energyCubic 10}
	{area 2 12}
}
```

- Up to the first radius of `area` the energy is full. From there it is energy x (first radius / distance)^3, as if the
  blast spread over the volume it has filled: at twice the first radius 1/8 is left, at three times 1/27. Past the
  second radius there is nothing.
- `energy` falls in a straight line to zero at the second radius. With the numbers above it leaves 8 at 4 m and 4 at
  8 m, `energyCubic` 1.25 and 0.16. So a blast moved to the new key needs a larger first radius to hurt as far out.
- The energy falls to E at first radius x cube root(energy / E). A first radius that grows with the cube root of the
  filler makes every distance grow with it.
- The first radius must be above 0. Write `energy` or `energyCubic`, not both: the last one counts.
- Set the second radius where the energy stops mattering, not far beyond. The game takes it as the reach of the shell
  or grenade, whatever energy is left there, and moves a shot or throw at anything nearer out to that distance.
  `{possibleDamageRadius 8}` in the item, in meters, sets this distance apart from the blast.
- In a script: `{blastwave c4 10 r0 2 r1 12 cubic}`.
- `explode_inventory` adds up the energies as before and makes a blast of the original kind.

**Penetration apart from damage.** In the original game one number, `projectileDamage` or its table, decides both what
a round goes through and how much it wears the plate. With a penetration of its own the two are apart:

```
{projectileDamageTable {0 20} {500 15}}          ; wears the plate
{projectilePenetrationTable {0 120} {500 90}}    ; goes through it
```

or `{projectilePenetration 120}`, which falls over the aim range by the weapon's curve, as `projectileDamage` does.

| | what it decides |
|---|---|
| penetration | which plates the round hurts at all (the threshold: the area's own, else the thickness / `projectileDamageThreshold`, else two thirds of the thickness), whether it goes through, how much of the round is left behind the plate, when `detonationThickness` sets it off |
| damage | how much of the plate a hit uses up: damage / durability, the durability being the thickness unless the mod sets it. At 1 the part behind breaks |
| `healthDamage` | the wound of a soldier, as before |

- On an 80 mm plate, hit square: damage 20 with penetration 120 goes through and takes a quarter of the plate, so the
  part breaks at the fourth hit on that spot. Damage 120 with penetration 60 stays outside but breaks the part at
  once. Damage 120 with penetration 20 does nothing.
- A round with no penetration left is stopped by the first solid thing and runs no hit scripts, whatever its damage
  ("hits at zero penetration", below). One with penetration left and no damage goes on through what it can pass.
- The key counts for every ammunition of the weapon, like the other parameters: put it in `{parameters "ap" ...}` for
  one. The value and the table replace each other, the last one read counts, and `{projectilePenetration -1}` goes
  back to the original rule.
- `{projectileDamage 0}` alone still counts as about 1, as in the original game. Use a table with 0 for a round that
  does not wear armor.
- The aim marker and the unit info show the penetration.
- `ricochetDamageClip` limits the larger of the two on a bounce.
- A HEAT round's jet: `{damage cumulative {distance 1} {damage 40} {penetration 150}}`.
- A blast: `{penetration 6}` beside `energy` or `energyCubic`, or `penetration 6` in the script action. It is what the
  full blast has against a plate's threshold, in place of 5 x energy, and falls with the distance as the energy does.
  `{energyCubic 10} {penetration 6}` kills soldiers but leaves plates over 9 mm alone. Scripts (`min_energy`) and
  soldiers still get the energy.

## What changes for your players

1. **In AS64 your mod becomes Enhanced only.** Once `as64/` with a valid `mod.info` is there, AS64 plays the mod only
   in Enhanced: a player in Classic who enables it is switched to Enhanced when the mods are applied. This is
   deliberate: Classic and Enhanced players can never play together, so a mod in both modes would split its players
   into two lobbies. Without an `as64/` version, a player can still use your mod in Enhanced, but only after a
   warning that Classic mods are not tested there. An `as64/` version removes the warning.
2. **Players on the original game see no difference.** It never reads `as64/`.
3. **Sub-mods follow their base.** A mod that requires yours plays in Enhanced too, without an `as64/` of its own.
   Their files are not adapted to Enhanced, so tell sub-mod authors to check theirs.
4. **Multiplayer**: `as64/` counts for the mod's check in a lobby. A player whose `as64/` differs from the host's is
   asked to sync, and the sync sends the whole folder.
5. **Workshop**: uploading the mod's folder uploads `as64/` with it.

## Checking it

- `s_mods` in the console lists each mod; yours should read `enhanced (as64/)`.
- `game.log` names a broken or too low `as64/mod.info` ("the mod has no Enhanced version") and an `as64/` folder
  that has no `mod.info`. In both cases the mod stays a Classic mod.
- `features` in the console shows the rules in force after your `features.set`.

## Keys only AS64 knows: the spread of a gun that cannot see its target

Two keys change the spread of a weapon while none of its unit's views has a straight, clear line to the spot it aims at.
A shell may fly there in an arc, the line of a view is always straight. The keys work in Classic and in Enhanced. Weapons
without them shoot as before.

**A factor**: half as much spread again for a howitzer that fires over a hill.

```
{spreading 4}
{noViewSpreadScale 1.5}
```

**A fixed amount** in meters: 3 m more at any distance.

```
{spreading 4}
{noViewSpreadAdd 3}
```

| Spread with a view | `{noViewSpreadScale 1.5}` | `{noViewSpreadAdd 3}` | both |
|---|---|---|---|
| 1 m | 1.5 m | 4 m | 4.5 m |
| 4 m | 6 m | 7 m | 9 m |

- The spread is the radius of the aim circle at the target: a larger one is less accurate. A factor below 1 or an amount
  below 0 makes the weapon more accurate without a view.
- With both keys the factor comes first, then the amount.
- The factor goes from 0 to 100, the amount from -1000 to 1000. Anything else is an error while loading, with a message.
- The result is never below 0. The keys never make the spread wider than the distance to the target.
- The keys come after everything else that changes a weapon's spread, such as the crew, movement and aimed fire. Ranging in
  (`zeroingAccuracy`) and `burstAccuracy` then work on the result, so a gun that ranges in also gets better without a view.
- The aim circle of direct control shows the changed spread, and its shape (see below).

**Grenades and other thrown weapons**: the keys go into the `throw` block of what is thrown, next to its `spreading`.
Here a grenade with a spread of 3.5 m at its full range of 25 m gets one of 7 m at a spot the soldier cannot see. The throw
itself is an arc, the line of the view is still straight.

```
{throw
	{range 25}
	{spreading 3.5}
	{noViewSpreadScale 2}
}
```

The game turns a throw by the angle that this spread has at the target, and because of the arc the grenade does not land
evenly around the spot. On level ground, thrown at 40 degrees over 25 m, it lands about here:

| Spread | To each side | Short of the spot | Past the spot |
|---|---|---|---|
| 3.5 m | up to 4.5 m | up to 1.5 m | 0.1 m |
| 7 m | up to 9 m | up to 4.5 m | 0.1 m |

**Flamethrowers**: the keys go into the weapon, as for a gun. The game lets a flame follow the barrel and does not use the
weapon's `spreading` for it. With one of the keys each burning piece of the flame leaves somewhere within the spread, with
and without a view. Without a `spreading` that spread is 0, so a factor alone does nothing and an amount
does. The pieces of this flame leave within 2 m of the aim at 40 m in view of the target and within 4 m without a view:

```
{aimRange 40}
{spreading 2}
{noViewSpreadScale 2}
```

- The view is checked once for each shot of the flame, and all its pieces keep that answer.
- The cone that the flame's effect has of its own (`emissionarea`) comes on top.
- On a unit with several flamethrowers, put each flame's effect (the one with the `entitygenerator`) on the `foresight`
  bone of its weapon. On a unit with one, any bone will do that no other weapon has as its `foresight`.

**Which views count**

- The views (`visor`) of the unit that fires, each from where it stands: the gunner's, the commander's, the driver's. One
  with a clear line is enough. A view whose seats are empty does not count, nor does one that is shut or out of action.
- For a unit aboard another, the views of that one too.
- Not a friend's view: a gun that fires at what a scout sees has no view of its own.
- Which way a view looks and how far it sees do not matter, only whether something is in between.

**What blocks the line**: what hides units from view in the game. That is the ground and everything with volumes that
hide, such as houses, walls, wrecks, vehicles and soldiers that stand still, bushes, and smoke if the mod's smoke
hides units. The game counts all of it as solid from the ground to its top, so there is no line under a bridge or a
roof. A bush does not block within the vision's `uncover` distance. What moves blocks nothing. The firing
unit and the unit it aims at do not block.

**Where the line ends**: at the spot aimed at. For an attack on a unit that is the part the gun aims at, so a tank behind
a wall is in view while the gun aims at a turret that shows. On the ground it is half a meter above the spot. A spot up
to 4 m deep in something, such as a wall aimed at in direct control, counts as in view if the line to it is clear up
to there.

- On dropped bombs the keys do nothing: a bomb falls from below the plane and has no spread. The weapon `thrower hand`
  itself does not take them, only what it throws does.
- In a weapon they count for every ammunition. Put them in `{parameters "he" ...}` for one, after those for the whole
  weapon. `{noViewSpreadScale 1}` and `{noViewSpreadAdd 0}` take them back in a file that inherits them.
- The original game and older versions of AS64 stop with an error on these keys. A mod for Classic in AS64 has them in
  its ordinary files and no longer runs there. A mod that must keep running there puts the changed files in `as64/`, and
  is then played in Enhanced only.

## What the aim circle shows

In direct control AS64 draws the spread of every weapon that has one, in Classic and in Enhanced, with and without the keys
above. The lines come from the same calculation as the shot.

- **Outer line**: every shot lands inside. It is a circle for an even spread, and stretched where the hits are: by
  `SpreadXYRatio` (over 1 wider than high, under 1 higher than wide), moved by `SpreadYAdjust`, wide and short for a
  grenade, and cut off at the far side for a gun near the end of its range.
- **Where it lies**: when the flight turns down by more than 20 degrees on the way (every thrown weapon, a mortar, a
  howitzer or a rocket at a distance) it lies where the shots first hit something, on the ground, a roof or a wall.
  For flatter shots the ground projection applies to terrain, level roofs and bridges. When aiming at a unit or wall
  or looking through the sight, the circle stays across the flight.
- **Slow rounds** whose flight turns down by at least 1.5 degrees over the weapon's range (from its `speed` and `gravity`)
  show their landing area up to half the aim distance beyond the target.
- **Fast rounds** and rounds with `reactive` keep the circle across the flight by default. Enable **Ground aim circle for
  fast rounds** in Options → Game to project it along the shot onto the local slope. The shallower the angle, the longer
  the oval, with no length limit. If the shot runs parallel to or away from the slope, the circle stays across the flight.
- **A throw with almost no spread** (under 0.55 m at the target) has a circle of 0.75 m. The spread of a throw comes from
  `{spreading N}` or its `RadiusFunction`; a `RadiusTable` counts for guns only. The function's distances are parts of the
  throw's `range`: `{spreading {SpreadRadius 0.5} {RadiusFunction 0 0 0.2 1 1 1}}` fills that circle from a fifth of the range
  on. A slow throw with a `constantSpeed` lands further before and behind the aim when it is near, so its function starts lower.
- **Inner line**: about half of the shots land inside. It is drawn only when the hits do not lie evenly: with a `SpreadPower`
  over 1.15 they gather towards the middle, with one under 0.85 towards the rim.
- **Flamethrowers**: the circle is the cone of the flame's own effect (`alpha0` and `alpha1` of the `entitygenerator`), and
  with one of the keys above the weapon's spread on top. A flame whose effect sends every piece straight ahead has no circle.

A gun that fires almost straight, with `SpreadPower` 1 and no `SpreadXYRatio`, keeps the plain circle.

## A key only AS64 knows: hits at zero penetration

AS64 stops a round whose penetration has run out (its `projectileDamageTable` or curve is at 0, its
`projectilePenetrationTable` where it has one, or armour and ricochets used it up) at the first solid thing it hits,
and runs none of the target's hit scripts (`bullet_hit`, `pierce`). In the original game it ran `bullet_hit` and flew
on through everything. This holds in Classic and in Enhanced.

Shells that burst where they hit run the scripts as before, whatever penetration is left: ammunition that cannot
ricochet (tagged `fg` or `no_ricochet`, or fired from a weapon with `{DisableRicochet}`) and that has a `damage` block
or no tag `bullet`. So HE, HEAT, white phosphorus, smoke and signal rounds with these tags need nothing.

Every other round with no penetration left calls the event `"bullet_spent"` on what it hits in place of `bullet_hit`,
once for each thing it hits. Use it for the spark, the dust and the sound, and leave wounds and damage out:

```
{on "bullet_spent"
	{if material "steel" {spawn "metal_hit_bul"}}
}
```

The conditions of `bullet_hit` work in it (`stuff`, `material`, `volume`). The original game and older versions of AS64
read the event and never call it, so it can stand in the mod's ordinary files. It counts there as one of the 255 events
a unit may have; a mod close to that limit keeps it in `as64/`. Ammunition tagged `bullet` does not set
off its own `damage` (the fire of an incendiary round) where such a hit stops it; on the ground it still does.

`{HitAtZeroPenetration}` in a weapon lets its rounds run `bullet_hit` and `pierce` anyway, and set off their `damage`.
They are still stopped.

- A weapon whose table is 0 from the start and that wounds by script needs it, a bayonet for example. So does a round
  that should hurt soldiers past the end of its table.
- It counts for every ammunition of the weapon: put it in `{parameters "ap" ...}` for one. `{HitAtZeroPenetration 0}`
  takes it back in a file that inherits it, in the same block it was set in.
- The original game and older versions of AS64 stop with an error on this key, so a mod that must keep running there
  puts the changed files in `as64/`. A last value just above 0 in the table, such as 0.05, does the same everywhere.

## Keys only AS64 knows: payback by flags and score

In a multiplayer preset (`set/multiplayer/games`), the `payback` block of a budget can have two more tables, in Classic
and in Enhanced. Each multiplies the rate at which the points of lost units come back:

```
{payback
	{cp          "0	30	40	50	70	80	90"}
	{restore     "2.25	1.875	0.75	0.50	0.40	0.30	0.20"}
	{flagRatio   "0 0.5 1"}       ; 0: the other team holds every flag, 0.5: even, 1: we do
	{flagFactor  "1.5 1 0.75"}    ; the rate times this
	{scoreRatio  "0.25 0.5 0.75"} ; 0.5: the player's score is the other players' average, 1: far above it
	{scoreFactor "1.25 1 0.8"}
	{scoreBase   500}             ; about the score of a medium tank: a higher number makes the score count less
}
```

- Use one table or both. Factors that fall help the side that is behind, factors that rise reward the one in front.
  Without a table everything plays as before.
- The flag table works in the modes that give points for flags (battle zones and its kin).
- Rows can have as many values as you want. The rows of the two new tables are split by spaces, commas or tabs. `cp` and
  `restore` are split by tabs only in Classic and in the original game, which read "0 30 40" as 0 alone; Enhanced takes
  spaces and commas there too.
- The budget's mode must be `custom` or `standard`: in the others no points of lost units come back.
- The original game and older versions of AS64 skip the new keys, so they can stand in your root files.
- In Enhanced the size of the teams counts as well, and the host can give each player a payback rate in the lobby. Both
  multiply your tables; your mod needs nothing for them.

## Conquest: your maps and battalions in the linked battles

The mode Conquest needs two files in `resource/set/multiplayer/conquest/`. Without them, or with an error in one, the
mode is off and its page shows the file, the line and what is wrong. A key the reader does not know is an error. The
original game never reads the files, so they can stand in the mod's ordinary folder. If your mod has an
`as64/` folder, `as64/resource/set/multiplayer/conquest/` is the better place: the original game never opens it.

`atlas.set`: the sides, the presets, the roads and the maps.

```
{conquest
	{axis "ger" "jap"}					; the armies of each side, by their name in the game
	{allies "usa" "rus"}
	{preset 43 "c:custom_120_43"}		; the preset of battle_zones for a year; 445 is 1944-45
	{road "east" "mp/conquest/road/east"	; id, title. One road or three
		{picture "pacific"}				; optional: the map picture, see below
		{armies "rus" "ger"}			; the armies that fight there
		{army "usa" 44 445}				; optional: an army that fights there in these years only
		{sector "kharkov" "mp/conquest/sector/kharkov" 43	; id, title, year. Exactly five, from the Allies' end
			{at 0.590 0.302}			; on the map picture, 0 to 1 from the left and from the top
			{places "3v3_medvedovka" "4v4_balakliia" "4v4_kurchatov"}	; the Axis' place, the middle, the Allies' place
			{large "8v8_a" "6v6_b" "6v6_c"}	; optional: for groups the maps above have too few seats for
			{more "4v4_d" "4v4_e" "4v4_f"}	; optional, up to 16 lines with the two above: other maps for the same three places. An operation with 5 or 7 places takes its outer places from them
			{name "4v4_balakliia" "mp/conquest/place/ridge"}	; optional: the title this map has in this sector only
		}
	}
	{map "4v4_balakliia" "mp/conquest/place/balakliia" 4	; every map above once: folder in lower case, title, seats of one side
		{centre "f1" "f8" "f9"}			; optional: the flags the holder has at the start of a Relief, 8 at most
		{flag "f1" "mp/conquest/flag/bridge"}	; optional: a flag's name in words
	}
}
```

- A title is a key of your localization or plain text. For the key `mp/conquest/formation/pz11` AS64 looks first for
  `as64/<language>/mp/conquest/formation/pz11` (`english`, `german`, `french`, `italian`, `spanish`, `brazilian`,
  `polish`, `czech`, `russian`), so one mod can have the names in every language. The names of roads, sectors, places and
  flags go from the host to the others with the operation: keep them in one language.
- An operation takes one of these lines and keeps it to its end. For a group of n players a side these are the lines
  whose three maps all have n seats or more, and the smallest of them at most n + 3; when there is none, the first line
  with enough seats. The host sees which one, can change it, and gets the next one for his next operation. A map can
  stand in several lines and sectors, but only once in a line. Give two lines after each other different maps in the
  middle: battle 1 is there. The checker prints how many lines each size of a group has.
- AS64 1.3.0 reads `more`. A build that does not know it gives an error and has no lists.
- A map needs `battle_zones.mi`, a start point for each seat of both teams, and a different name for every flag: the AI
  finds a flag by its name, so of two with one name it goes for the first only. The Axis is always team `a`: do not take
  a landing map where team `a` comes from the sea.
- `picture` is the name of a texture in `/interface/conquest/`: `pacific` and `burma` are in AS64, and a mod can add its own, 2560
  by 1376 pixels. Without it the road is on the picture of Europe and Africa. The world map shows the roads of one picture at a
  time. Keep the sectors a tenth of the picture away from its left and right edge.
- `name` is for a map that stands for several places on different roads. The map must be in one of the sector's lines.
- Without `centre`, a Relief takes the third of the flags nearest to the middle of the two teams' start points.

`battalions.set`: what a player leads in a whole operation. Give each army one battalion for each year, or formations
from which the player chooses, or both.

```
{conquest
	{battalion "rus" "mp/conquest/battalion/rifle_ru"	; army, title
		{years 44 445 45}
		{first											; the companies first, second, third, support and armour: all five
			{rifle "riflemans(rus)" 12 4 11 142}		; {role "purchase card" units platoon men price}
			{machine_gun "mgs2(rus)" 4 2 2 39}
		}
		...
	}
	{battalion "ger" "mp/conquest/formation/pz11"		; a formation: the player chooses it by its title
		{id "ger_11_panzer"}							; letters, digits, _ and -, 32 at most: saves keep it, so do not change it
		{type "panzer"}									; optional: what kind it is, one word; the player's list has a heading for it
		{unit "Panzergrenadier Regiment 110"}			; optional: the real unit, one line, a text key or plain text
		{table "KStN 1114 (gp), 1943"}					; optional: the table of organisation it follows, the same
		{roads "east"}									; optional: only on these roads
		{sectors "dnieper" "bulge"}						; optional: it fought there, so it stands first there
		{years 43 44}
		{first ...}										; first is a must, the other four are optional
		{armour
			{medium_tank "pz4h" 14 4 5 600}
			{heavy_tank "pz6e" 3 3 5 1100 attached}		; "attached" at the end: from the division or a higher unit
		}
	}
	{attached "ger_503_tiger" "ger" "mp/conquest/company/tiger503"	; id, army, title
		{years 43 44}
		{roads "east"}									; optional, as {sectors}
		{without "ger_ss_leib"}							; optional: not for these formations. {only ...}: for these alone
		{unit "Heavy Tank Battalion 503"}				; optional, as {table}
		{units {heavy_tank "pz6e" 2 1 5 1100}}
	}
	{points {43 280} {44 330}}							; optional: what the force of one player may cost, by year
}
```

- **Which one a player gets.** With formations for an army and a year, the player chooses one of them and, if he wants,
  one attached company of the corps or army. An army's battalion without an `id` is then for its AI players and for
  operations that began before the mod had formations. Without formations everybody has the battalion without an `id`.
- Several blocks can have one `id`, each for other years: the formation in 1943 and in 1944.
- No formation of the army has the road in its `roads`: all of the year are offered there, when the army also has a
  battalion without an `id` for the year; without one the army does not fight on that road in that year.
- **In a campaign** each operation is one year later than the last, so the front can be in a sector in a later year than the
  sector's own. The lists of that year count then, after 1945 the ones of 1945. An army with fewer than three formations
  for the road and year gets the ones of the other roads of the theatre too, with fewer than two attached companies or
  sections likewise. A theatre is all roads with a common army of the Axis. A `preset` and battalions for each year up to
  45 are good to have: without them the campaign stays with the last year that has both.
  An army that has no formation for a later year keeps the ones of its last year. A player can keep his formation in later
  years: its cards then come from the preset of its own year, so that preset must stay in the mod. The game gives these
  cards names that start with `cq43_`: do not use such names for cards of your own.
- **The page where he chooses** groups the formations by `type`, in the order of the first one of each. It has a heading in
  all languages for `infantry light_infantry motorised rifle naval panzergrenadier panzer tank mechanised armoured
  parachute airborne mountain engineer special cavalry marine`; another word stands there as you write it. Lines that end in
  `attached` stand at the right of the page, the battalion's own at the left; it changes nothing else. A company can have the same
  card in two lines when one of them has `attached`.
  A card that your mod sells for special points costs `price` in MP in a Conquest battle, as every other one does: nothing
  there costs special points. Give one card the same price in every line.
  A `unit` or `table` of more than about 90 letters is cut on a small screen.
- `units`: how many there are at full strength. `platoon`: how many are one platoon; the game
  does not use it now. `men` (with the crew) and
  `price` belong to one unit and repeat the card. A battalion has at most 36 lines, an attached company 6. An army has at
  most 64 formations and 64 attached companies in a year.
- Roles: `rifle assault officer engineer sniper machine_gun at_infantry mortar at_gun infantry_gun aa_gun artillery
  light_vehicle transport light_tank medium_tank heavy_tank tank_destroyer assault_gun`. A Relief starts with two
  `machine_gun` units, of the support company if it has some, and two squads: `rifle`, else `assault`, else `engineer`.
- `points`: 100 MP of a formation or an attached company at full strength are one point. The players of a side share the
  points of their seats: one can use more while the others use less. A year that is not there has no limit. An army's
  cheapest formation is always allowed.
- After a lost battle a player whose side is behind can call a second attached company for the rest of the operation: one
  of at most 90 points, or the cheapest when all cost more. So give an army two companies or more in each year.
- A card must be for sale to that army in that year's preset, or at least be in the unit list that the preset loads (a
  tank of 1944 in 1945, or an army's cards that the mod sells in later years only: who has it in his force can buy it), and two cards of one army must not take turns on one button.
- Formations do not have to be equal in strength or in total price. All players still get the same money in a battle.
- An AI player leads a formation too in an operation that has them. Its guns and vehicles are those of the formation, so
  its Lua tables should name them; with fewer than three it buys from all of its army's.

**Cards that only this mode sells**: `units_44-45.set`, `units_43.set` and so on in the same folder, one file for each
unit list, with the name that the preset has in `{apply "units_44-45"}`. The format is that of the unit lists. The
file is optional and is read after the preset's own list, in a Conquest battle only: no other match has its cards, and no
bot buys them there.

```
{units
	(include "/set/multiplayer/units/_macros.inc")	; macros are not carried over from the preset's list
	{"pz6e_cq(rus)"
		{charge 300} {fore -1.0} {cost 1300} {level 1}
		{tags "44 45 rus"} {group "cq_e1"} {button "v4"}
		{content "pz6e ( mp/rus/tankman:4 mp/rus/tankman2:1 )"}
		{info "pz6e"}		; without a picture of its own the card has that of this one
	}
}
```

- The soldiers and vehicles in `content` must be in the preset's list, or in this file. The file only adds: a name that the
  preset's list has already is passed over, with a line in the game log.
- A card's picture is `/interface/scene/unit_icon/<card>`. Without one the card has that of the card it is a version of: the
  name without `_cq`, `_drop`, a year or an army at its end, or the same squad of an army that wears much the same. Give a card
  a picture of its own where none of these exists; an `.ebm` file that names the four frames of another picture is enough. The
  console command `cq_pictures` lists the cards that have none.
- The tags need the army and a tag of the preset's `unitset`, as every card does. Its name is the text `desc/entity/<card>`.
  Translations are optional: AS64 takes the text `as64/<language>/desc/entity/<card>` first, for example from a file
  `as64/localization/as64/#my_cards_german.lng` with the blocks `{tags {"german" {"desc" {"entity" {"<card>" "..."}}}}}`.
- A gun that lands by parachute (a carrier whose script spawns the gun) comes home when half of its crew lives.

`sections.set`: the sections, a small third choice beside the formation. The file is optional.

```
{conquest
	{section "sec_karl" "ger" "mp/conquest/section/karl"	; id, army, title
		{years 44 445}
		{sectors "vistula" "ardennes"}		; optional: only in these sectors; without it in every sector of its years
		{unique}							; optional: one player of a side can have it
		{unit "mp/conquest/unit/karl"}		; optional: the real unit
		{table "mp/conquest/table/karl"}	; optional: the table or report the list rests on
		{units
			{artillery "karlthor_cq(ger)" 1 1 5 1600}	; {role "purchase card" units platoon men price}
			{transport "blitz3_6art" 2 2 2 300}
		}
	}
}
```

- A section has 1 to 6 units of at most 3 cards, and costs at most 40 points. 100 MP are 1 point.
- A section can have several lists, each in a block with the same id and different years.
- A section keeps its losses: no unit of it is replaced during the operation.

`sections_supply.set`: sections of supply units, in the same format and with the role `supply`. The file is optional. A
section of supply units costs no points. An AI player can have it. Do not write the role `supply` in `sections.set`:
AS64 builds without supply units refuse it and turn the mode off.

```
{conquest
	{section "sec_ger_ammo" "ger" "mp/conquest/section/ammo"
		{years 42 43 44 445 45}
		{units
			{supply "blitz3_6art" 2 2 2 300}
		}
	}
}
```

`supply.set`: the supply units of the battalions, trucks, carriers and crates with ammunition. The file is optional. Without it a
battalion has only the supply units that its own lines name.

```
{conquest
	{supply "ger"								; army
		{years 43 44}
		{formations "ger_305_infantry" "ger_78_sturm"}	; the ids of formations in battalions.set or battalions_pacific.set
		{plain}									; optional: also the army's battalion without an id
		{units
			{supply "blitz3_6art" 2 2 2 300}	; {supply "purchase card" units platoon men price}
			{supply "ammo_box_ger_inf" 3 1 2 25}
		}
	}
}
```

- A list needs `years`, `units`, and `formations` or `plain`. It has at most 8 lines, all with the role `supply`.
- A formation can stand in one list for each of its years.
- Supply units cost their side no points. They stand in the support company, and a Relief has them from the start.
- They are in operations with the rule for the ammunition stock only. There a unit that supplies others takes its load
  from its player's stock for the whole operation, also a truck or half-track of another role.
- One point of the stock is one point of the mod's supply units. So the prices of ammunition in the mod's supply lists
  decide how long a stock lasts. A piece that no list has costs 1 point.
- AS64 builds without this file's reader ignore it. The role `supply` in `battalions.set` turns the mode off there.

`replacements.set`: how much comes back between two battles, and how large the stocks are. The file is optional. What it does not
name keeps the number below, which is AS64's own.

```
{conquest
	{men								; soldiers, for squads and crews
		{start 0}						; men in a player's pool when he joins the operation, 0 to 1000
		{back 5}						; new men after a battle, percent of all men in a full battalion, 0 to 100
		{back_behind 10}				; the same for the side that is behind on the line of places
		{missing 10}					; recovered men on top of them, percent of the men that the battalion lacks, 0 to 100
		{missing_behind 20}
	}
	{units								; lost vehicles, guns and heavy weapons
		{back 10}						; percent of the lost units, 0 to 100
		{back_behind 20}
	}
	{ammunition							; each type of round
		{battle 50}						; stock for each battle, percent of what the formation carries fully loaded, 1 to 1000
		{battle_section 75}				; the same with an ammunition section
		{back 10}						; percent of the used rounds that come back, 0 to 100
		{back_behind 20}
		{captured 25}					; percent of the ammunition that the enemy left on the field, for the winners, 0 to 100
	}
	{fuel
		{battle 1500}					; stock for each battle, liters, 0 to 100000
		{back 10}						; percent of the used fuel that comes back, 0 to 100
		{back_behind 20}
	}
	{company							; the second attached company that a side can call when it is behind
		{points 90}						; the dearest company that can be called, 0 to 999
		{money 0}						; extra MP for its player in its first battle, 0 to 50000
	}
	{wrecks								; vehicles and guns that burnt out or exploded on ground that their side holds at the end
		{back 10}						; percent of them that are repaired, 0 to 100
		{battles 4}						; the longest repair in battles, 1 to 9; the shortest one takes half of it
	}
	{campaign
		{old_units 5}					; units that a player can take from his old formation into a new one, 0 to 10
		{men 25}						; new men before the next operation, percent of all men in a full battalion, 0 to 100
		{men_missing 50}				; and then percent of the men that are still missing, 0 to 100
		{back 50}						; percent of the other losses: vehicles, guns, ammunition and fuel, 25 to 100
	}
	{parachute							; squads that arrive by parachute, once in each operation
		{price 150}						; MP for a squad that jumps, percent of its card's price, 0 to 1000; 0 turns the block off
		{on_foot 83}					; MP for the same squad after its jump, percent of its card's price, 0 to 1000
	}
}
```

- All numbers are whole numbers. An unknown name, a name that is there twice or a number outside its range turns the mode off, and
  its page names the line.
- An operation takes the numbers when it is made. A change of the file is for new operations.
- `back`, `back_behind`, `missing`, `missing_behind`, `men`, `men_missing` and `battles` in each block are the reinforcement
  rates. The host can change them for a new operation and before each battle. The file's numbers are his preset Standard. Low has
  half of each percentage. High has twice as much, and for `back` and `men_missing` of `campaign` half of what is missing to 100
  more. The other numbers are only in this file.
- A battalion never has more men than at full strength. In a campaign it begins with at least 25 percent of them, also with lower
  numbers in `campaign`.
- The next operation of a group campaign starts with the rates of the last one and with the file's other numbers.
- Operations with other numbers than AS64's do not count for the world war. The page for a new operation says so.
- With the rule for replacements off, `units` is for squads too. Fuel, ammunition and men need their own rules.
- `parachute` is for infantry cards whose only carrier is an airborne spawner: an invisible vehicle that a script empties in the
  air. Their file names should contain `_drop`, because the pages outside a battle go by the name. The points of the formation
  and the command points don't change. Guns that a script drops keep their price and always arrive by parachute.
- `points` is a limit, not a switch: when every company costs more, a player can call the cheapest one.
- AS64 builds without this file's reader ignore it.

**More roads.** `atlas_pacific.set` and `battalions_pacific.set` in the same folder are optional. AS64 reads them after the two
files above, in the same format. Use both or none.

- `atlas_pacific.set` has `road` and `map` blocks only. The sides, the presets and the armies are those of `atlas.set`. A map that
  `atlas.set` describes needs no second `map` block.
- `battalions_pacific.set` adds formations and attached companies. An army still has one battalion without an `id` a year in both
  files together.
- All files together have at most 8 roads. The world war uses the ones of `atlas.set`.
- Older versions of AS64 ignore the two files, but `picture`, `name`, `army` or a fourth road in `atlas.set` turns the mode off there. Put
  them in `atlas_pacific.set`.
- `units_44-45_pacific.set` and so on can hold the cards of `battalions_pacific.set` (see above).
- The texts for `battalions_pacific.set` can stand in a file of their own, `#robz_conquest_pacific.lng`: the checker reads it too.

`tests/conquest/check_conquest_data.py` of the AS64 repository (Python 3) checks these files against your mod, prints
the tables with men, tanks and total prices, writes `men` and `price` from the cards (`--fix`), and lists what an army can buy (`--cards rus 43`).

## Keys only AS64 knows: burst length by distance

The original game has two burst lengths, `short` and `long`, and `rangeKoef` sets where one takes over from the other.
In AS64 a weapon can have as many lengths as you want, in Classic and in Enhanced. Two keys in the `burst` block give
them, as points of `{distance shots}` or `{distance shots random}`. Distances are in meters.

**In steps**: each length holds until the distance of the next point.

```
{burst {min 3}
	{distanceSteps {0 20 5} {100 10 3} {300 4 1}}
}
```

**With interpolation**: between two points the length changes in a straight line.

```
{burst {min 3}
	{distanceTable {0 20 5} {100 10 3} {300 4 1}}
}
```

| Target at | 50 m | 100 m | 200 m | 300 m and beyond |
|---|---|---|---|---|
| `distanceSteps` | 20 | 10 | 10 | 4 |
| `distanceTable` | 15 | 10 | 7 | 4 |

- `random` works as the second number of `short` and `long`: `{100 10 3}` gives 7 to 13 shots. It is optional, and
  `distanceTable` interpolates it too.
- The first point also holds nearer than its distance, the last one at any distance beyond. There is no single shot
  beyond the aim range as with `short` and `long`: end the list with a point such as `{400 1}` for that.
- One point is enough: `{distanceSteps {0 8}}` is the same length everywhere.
- The order of the points in the file does not matter. Of two points at the same distance the later one holds from
  there on, so `{distanceTable {0 20} {100 10} {100 5} {300 2}}` is a line with a step at 100 m.
- A distance below 0, fewer than 1 shot or a random part below 0 is an error while loading, with a message.
- Lengths are rounded to whole shots. `min` and the difficulty's burst factors count as before. Only automatic weapons
  fire bursts.

**Where they count**: for every burst whose length the game chooses. That is soldiers, attack and suppression orders, and
the guns of vehicles and emplacements. In the original game those guns always fire the `long` burst when they fire on
their own, so with these keys their bursts depend on the distance for the first time. A mission script that asks for
`short` or `long` by name still gets these two, so keep them in the file if your missions do. In direct control the
player holds the trigger, as before.

**With the other keys, and in files that inherit from others**

- `distanceSteps` and `distanceTable` replace each other, the last one read counts. Either replaces the choice between
  `short` and `long`, also when both are in one `burst` block.
- A file that inherits points and has a `burst` block with `short`, `long` or `rangeKoef` but no points goes back to
  the original rule. An empty `{distanceSteps}` does the same.
- A weapon without these keys fires as before.

The original game and older versions of AS64 stop with an error on these keys. A mod for Classic in AS64 has them in its
ordinary files and no longer runs there. A mod that must keep running there puts the changed files in `as64/`, and
is then played in Enhanced only.

## Keys only AS64 knows: zeroing after the weapon has recovered

`zeroingAccuracy` makes a weapon more accurate with every round it fires at one spot. Two keys let this bonus count only
while the weapon is at its base accuracy. They work in Classic and in Enhanced. Weapons without them shoot as before.

**After motion**: no bonus while the place's `AccuracyByMotion` still makes the weapon less accurate.

```
{zeroingAccuracy 0.9 0.8 0.5 0.4}
{zeroingAfterMotion}
```

**After a burst**: no bonus for the rounds of a burst that `burstAccuracy` makes less accurate than its first.

```
{zeroingAccuracy 1 1 1 1 0.95 0.95 0.95 0.95 0.95 0.9 0.9 0.9 0.9 0.9 0.8 0.8 0.8 0.8 0.8 0.7}
{zeroingAfterBurst}
```

A machine gun with this table and `{burstAccuracy 100 96 92 88 84 80 75 70 50 30 10}`, spread 1.8 m, in bursts of 5 with
a pause of more than `burstRecoveryTime` between them:

| Round | 1 | 5 | 6 | 7 | 21 | 22 | 25 |
|---|---|---|---|---|---|---|---|
| without the key | 1.80 m | 1.96 m | 1.71 m | 1.75 m | 1.26 m | 1.29 m | 1.37 m |
| `{zeroingAfterBurst}` | 1.80 m | 1.96 m | 1.71 m | 1.84 m | 1.26 m | 1.84 m | 1.96 m |

- Only the bonus waits. The rounds fired meanwhile still count, so the whole bonus is there at once when the weapon has
  recovered. The count starts again as before: when the weapon has moved 5 m or the aim 10 m since the last round.
- **At base after motion**: the accuracy by motion is at 99 % or more. The weapon gets there during `ordertime`, once
  its aiming bone neither moves nor turns.
- **At base after a burst**: the next round's `burstAccuracy` value is not below the first one. With `100 100 100 80`
  the first three rounds of each burst keep the bonus. A new burst begins `burstRecoveryTime` seconds after the last
  round, so a weapon that fires more slowly than that never loses the bonus.
- With both keys the weapon has to be at base in both ways.
- Values above 1 in `zeroingAccuracy`, which make a weapon less accurate, wait too.
- The aim circle of direct control shows the spread with or without the bonus, as the next round has it.
- The keys do nothing without `zeroingAccuracy`. `zeroingAfterBurst` does nothing with `burstSpreadCount`, whose bursts
  keep the first round's accuracy.
- They count for the whole weapon, as `zeroingAccuracy` does, also when they stand in a `parameters` block.
  `{zeroingAfterMotion 0}` and `{zeroingAfterBurst 0}` take them back in a file that inherits them.
- The original game and older versions of AS64 stop with an error on these keys. A mod for Classic in AS64 has them in
  its ordinary files and no longer runs there. A mod that must keep running there puts the changed files in `as64/`, and
  is then played in Enhanced only.

## A tag only AS64 knows: weapons that need a mount

A weapon tagged `mount_only` is never in a soldier's hands. He picks it up, carries it, drops it and hands it over like
any item, and a tripod, stand or vehicle fires it as before. He does not choose it in a fight, the weapon slot and the
weapon keys pass over it, and picking one up leaves his own weapon in his hands. His icons, his portrait and his place in
Spread go by his other weapons. This holds in Classic and in Enhanced.

```
{from "pattern mgun"
	{tag "itemin2hands mount_only"}
}
```

The original game and older versions of AS64 read the tag and do nothing with it, so it can stand in the mod's ordinary
files. A mod that wants to stop the shot there too needs a script (`{weapon_work "hand_right" 0}`).

## Changing a unit card by repeating it

A unit card that stands in the multiplayer unit lists again, under the same name, changes the first one:
`{"Lancia1ZM" {cw 2}}`. In AS64 capital letters make no difference to the name, in Classic and in Enhanced. The original
game and older versions of AS64 miss a repeat typed with a capital letter and can lose the unit from the buy menu, so
type card names in lower case if your mod must run there too.

- **Give every key that matters.** A key the repeat leaves out keeps the value it had. That also counts for a preset
  whose `apply` takes the other units away with `remove`: a card it gives again without `cp` keeps the old `cp`.
- **Older replays.** A repeat that now finds its card no longer takes a number of its own, and replays name what was
  bought by that number. In such a mod, a replay recorded with an older version of AS64 can buy other units.

## Keys only AS64 knows: what a lost unit gives back

In a multiplayer match, the MP price of a lost unit comes back over time when the budget's mode is `custom` or
`standard`, and SP never do. In AS64 a buy card (`set/multiplayer/units`) can set both itself, in Classic and in
Enhanced:

```
{"my_tank"            ; bought with MP
	{cost 100}
	{payback 60}      ; 60 MP come back, not 100
	...
}
{"my_hero_tank"       ; bought with SP
	{cost 3}
	{payback 1}       ; 1 SP comes back
	{payback_mp 300}  ; and 300 MP
	...
}
```

- `payback` goes to the budget that paid for the card. `{payback 0}` gives nothing back. Without the key, or with a
  value below 0, the card does what it does in the original game.
- `payback_mp` goes to MP (the preset's budget named `vehicle`), whatever budget paid for the card, on top of what
  goes to its own budget. Without the key, or at 0 and below, there is none. Use one key, both or neither. On a card
  bought with MP the two add up. Both keys need a card whose `button` is in a budget's `buttons`.
- How the points come back depends on the budget they go to. Modes `custom` and `standard`: over time, by the preset's
  `payback` table. No mode, as SP usually have, or `without_update`: at once. Modes `with_update` (waves) and
  `fullpayback`: nothing comes back.
- Both can be above the price. While a budget still grows it holds no more than its limit of the moment, so what
  comes back above that is lost.
- The bought card decides for all of its `content`. Both amounts are split over the vehicle and its crew, or the
  soldiers of a squad, by the `cost` of their own cards (1 when the card names none), as the price is. A unit
  without a card under its own name has no share, the others have it all, and with no such card at all nothing
  comes back. The units' own keys count only when they are bought by themselves.
- In a macro that writes `{payback %payback}`, every card has to pass a number: `payback(-1)` for one that keeps the
  original rule.
- A unit counts as lost when it dies, leaves the map or stops belonging to your side, so also when the enemy crews
  your empty tank. Command points are not touched.
- Take care with units that leave the map alive, such as a plane that flies off: they pay back too. When
  all that comes back reaches the price, the player can call them again and again for free. An MP card with only
  `payback_mp` does that in the modes `custom` and `standard`: it gives back its price and `payback_mp` on top.
- A file read later (a preset's `apply`) that gives the card again without a key keeps the earlier value, as for
  every other key.
- A Conquest battle gives nothing back for lost units, whatever the keys say.
- The original game and older versions of AS64 skip the keys and play by the original rule, so they can stand in your
  root files. They must be numbers: anything else stops the match from starting in AS64.

## Keys for your actions

A player can give a key to every action file of your mod that has a button on the order panel, in Classic and in
Enhanced: Options, Keys, the key map, under "From mods". You add nothing for it. An action is there when it has both of
these, as any order with a button has:

`resource/interface/action/deploy_wire.set`

```
{action
	{target ground}
	{button "deploy_wire"}
	...
}
```

an entry in one of the panel's layouts, `resource/set/panel_control/right_main.set`, `right_attack.set` or
`right_useitem.set`

```
{deploy_wire
	{condition "human"}
}
```

and it is shown there by the button's texts

```
{"actionbar"
	{"deploy_wire" "Barbed wire"}
	{"deploy_wire"
		{"action" "A soldier puts up barbed wire at the point you click"}
	}
}
```

- The words `human`, `vehicle`, `tank`, `tractor` and `cannon` of the layout's `condition` also say for which units the
  keyboard picture shows the action, and which keys clash with it. Without one it counts for soldiers, and for vehicles
  and guns too when the action has `{able_vehicle}`.
- A key does what a click on the button does, and only while the units selected meet the button's `condition` and your
  selector. So two actions for different units can share a key, and an action you take off the panel cannot be used by
  key. It works the same in multiplayer and in replays.
- The orders the original game has keys for (attack, attack_ground, attack_melee, cancel, drop, emit, examine, heal,
  repair, rotate, attach, bazooka_shot and the three throw_..._grenade) ask only the selector, as they do there.
- When a player switches your mod off, the keys he gave to its actions are kept for when he switches it on again. They
  go by the action's file name: rename the file and he has to set the key again.

## The burst mode

In Enhanced, players can set machine guns and automatic cannons to short bursts with a button on the attack page (the
feature `burstMode`). Your weapons take part when they have `{Automatic}` and a `{Burst ...}` block whose `Short` or
`Long` is two shots or more; the lengths are the ones fired. In soldiers' hands only weapons tagged `mgun` do. Units
start on full auto, which fires as the original game does.

- **A unit that starts in burst mode**: add `as64_burst_mode` to its description's tags, or give it the tag in a script
  (`{tags add "as64_burst_mode"}`). The player can switch it off, and bots fire bursts with it too.
- **Your mod has a burst mode of its own**: while one of your order panel layouts has an item named `burst_mode`, AS64
  shows no button, so the two never act on one weapon. To hand over to AS64's, put yours in a block that AS64 skips
  where it has its own:

  ```
  (mod not "as64_burst_mode"
  	{burst_mode
  		{position 3 1}
  	}
  )
  ```

  Do the same for the scripts behind it. `(mod "as64_burst_mode" ...)` is the other way round. The original game,
  Classic and older versions of AS64 read the first and skip the second.
- **No burst mode at all**: `{burstMode 0}` in `as64/resource/set/features.set`.

## The unit card

In Enhanced the info button of the purchase panel opens a card with every plate, every round and every machine gun of a
vehicle or gun, and a table of the soldiers of a squad. A purchase card with several units has a tab for each. It reads your entities and weapons as they are. You can name the plates in your localization, by the name of
the volume in the entity's file:

```
{info
	{armor_volume
		{"body1" "Lower hull"}
		{"body2" "Upper hull"}
		{"zip1" ""}
	}
}
```

- The table has a row for the hull and one for the turret: the first volume of each. The other volumes with a name, also one AS64
  has no name for, are in the row's tooltip. An empty text takes the volume off the card.
- Without your names AS64 names the common ones: `body` Hull, `turret` Turret, `mantlet`, `engine`, `cabin`, `cupola`, `shield`.
  A number at the end does not matter: `body2` is Hull too. Volumes that share a name and differ are numbered.
- On an entity with the tag `tank`, a volume or its component tagged `shield` is a skirt: it has no row, and its thickness
  stands behind the plate it covers, `30+5`.
- **The description** is `info/entity/<unit>` or `info/squad/<card>`, as in the original game. A unit without one opens on its
  specifications. Your `as64/localization/info.lng` replaces your `localization/info.lng` in Enhanced alone, so
  numbers that the card now shows need not stand in the text there.
- **What your files do not say** is in `/set/as64/unit_info.set`. Your `as64/resource/set/as64/unit_info.set` replaces AS64's
  whole:

```
{unit_info
	{distances 20 100 170 250 "tankgun"}
	{distances by_range "howitzer"}
	{spaced "shield" "shield*"}
	{items_hide "bandage" "small_shovel"}
}
```

  `distances` are the four at which the card tells the penetration of the weapons with these tags; the first block that names
  a weapon counts. `by_range`, also for a weapon no block names, is 10, 40, 70 and 100 % of the weapon's own range. `spaced` are
  the tags of skirts and add-on plates, on the volume or its component; with a star, the start of the volume's name. One found
  by its name that covers no other plate keeps a row of its own. `items_hide` and `items_show` choose what the table of soldiers names.
- **The icon of a soldier** is that of the match statistics, `interface/scene/unit_icon/<icon>(<nationality>)` from the breed's
  `{icon}` and `{nationality}`; if there is no such picture, the squad bar's badge of its `{portrait}`.
- **The game's own card**: `{unitInfo 0}` in `as64/resource/set/features.set`.

## The trenches

In Enhanced, AS64 brings its own trenches: Trench Engineers dig them, build pits, posts and walls on them and repair them.
Your mod gets them without doing anything if it keeps the game's item page (`set/panel_control/right_useitem.set`) and unit
lists. If it has its own:

- **The button** is `{fw3_dig {condition "human"}}` in your `right_useitem.set`. The other tools are in the trench's own menu.
- **Who digs**: soldiers whose breed file begins with `fw3_`, with the item `trench_spade`; `sandbag_kit` is for walls and roofs.
- **Times and costs** are in `/set/as64/field_work.set`. Your `as64/resource/set/as64/field_work.set` replaces it whole; `{off}` as
  the first line of its list takes the trench tools away.
- **Damage** is in `/set/interaction_entity/fieldworks.inc`. If you replace `entity.set`, include it there, after your own files.
- **Your own digging** can stay for the original game and leave where the trenches exist, in the same file:

```
(mod not "as64_trenches"
	{my_trench {condition "human"}}
)
(mod "as64_trenches"
	{fw3_dig {condition "human"}}
)
```

  The original game, Classic and older versions of AS64 read the first and skip the second.

## Not this: a mod made only for AS64

A mod whose root `mod.info` has `MinGameVersion "3.301"` is made for Enhanced only, and the original game
refuses it. Such a mod has no use for `as64/` (it is ignored): its root is already Enhanced data. Use that when you
do not need the original game at all.
