# wrenchroom reference

How wrenchroom reads a model, which tools it tries and how, and what each report
says, in detail. The [README](../README.md) is the place to start; this is where the
rules and the figures behind them are written down.

- [Reading the model](#reading-the-model)
- [Finding fasteners](#finding-fasteners)
- [Which end a tool comes from](#which-end-a-tool-comes-from)
- [How each tool is tried](#how-each-tool-is-tried)
- [Verdicts, and what decided them](#verdicts-and-what-decided-them)
- [Pairs, extraction and states](#pairs-extraction-and-states)
- [Fixed threads](#fixed-threads)
- [Kits](#kits)
- [Your own tools](#your-own-tools)
- [Room for a hand](#room-for-a-hand)
- [The sidecar's globs](#the-sidecars-globs)
- [Reports](#reports)
- [The tools a model needs](#the-tools-a-model-needs)
- [Clashes](#clashes)
- [Build order](#build-order)
- [Connectors](#connectors)
- [Collision engines and speed](#collision-engines-and-speed)
- [Standards](#standards)
- [The golden bench](#the-golden-bench)

## Reading the model

`wrenchroom check model.step` reads a STEP assembly with its part names kept, and
repeats made unique. A part drawn as several solids, a nut and its washer, is one
part to a rule, to detection and to every glob that names it
([the sidecar's globs](#the-sidecars-globs)): its largest solid keeps the name and the
rest go with it. A fastener so drawn, a bolt whose head and shank are two solids, is
read from all of them and checked as one part, whichever solid is the larger (issue
#210): its drive, its size, its seat and what is told of it are the whole part's, and
a report names it and no piece of it. A part with no name of its own takes its assembly's: the names OCCT makes
up for one (`=>[0:1:1:32]`, `SOLID`, `ASSEMBLY`) say nothing of what it is. From Python, `Assembly.from_shapes([(name, shape), ...])` takes build123d
shapes as they are, each pair one part.

A part drawn as a surface, not a solid, is read for what it bounds. A closed shell, as
some exporters write a solid, is the solid it bounds. An open shell or loose faces
bound nothing a tool could meet, so the part is left out, and every report says so and
names it (`NOTE 2 parts drawn as surfaces, not solids, are left out, as nothing can
meet them: ...`, `surfaces` in the JSON, and the `not checked` line). A sidecar rule
naming only such a part says that, and fails the run, rather than "renamed part?"; an
ignore naming one is satisfied (issue #104).

## Finding fasteners

No sidecar is needed for named parts. Fasteners are found from their part names (ISO
and DIN designations, ASME's (`ANSI B18.6.3`, `ASME B18.3`), McMaster-Carr numbers,
descriptions such as `M6x20 SHCS` or `hex nut M8`, `M3 Hexnut` with the words run
together, code-CAD names such as `lift_link_bolt`) and completed from their
solids: the drive the model shows (a hex, a hex socket, a Torx recess, a cross, a
slot, a carriage bolt's square neck) and the size that drive or the shank gives.

A cross recess is read as makers draw one (issue #115): four wings at right angles
round the axis, each a pair of walls facing each other at one offset, out along the
wing, the walls leaning up to 10 degrees off the axis. Whatever closes the wings' ends
(square, or sloping in to the centre) or fills between them (V faces) doesn't matter,
and its size is the wings' span, which the comment `detect` writes gives (`a cross
3.20 across its wings`). A Torx recess is read from its lobes (issue #124): six round
walls along the axis, the recess inside them, of one radius, their own axes at one
offset and 60 degrees apart. Its point to point (`a Torx recess 4.50 point to
point`) is twice the offset and the radius, and decides its size as a rule's
`across_flats:` does (below). A head whose solid shows a recess with walls that is no
hex socket, Torx, cross or slot (a square's, a pin spanner's holes, lobes drawn as
splines) isn't guessed from its outline, as a button or socket head a hex key would
turn: unless its name says the head, it is not covered, and says so.

A head drawn as a plain cylinder is held to the standards' outlines for its size (an
M5 head 9.5 across and 2.75 high is ISO 7380-1's button head, not ISO 4762's socket
head), and where none fits, its head is a guess from its proportions: detection's
confidence is low, and the check says so (`NOTE screw: its head is a guess: ...`, and
`notes` in the JSON). A head is countersunk only where its own cone runs from the
shank out to its rim at 82 to 120 degrees: the chamfers, socket mouths, drill points
and chamfered tips makers' models are full of are cones too, and none of them makes
a head countersunk. Which keyed head (socket, button, countersunk) a hex socket sits
in is the outline's to say, so where the name gives one (`M3x16 BHCS`, `ISO 4762`),
the name's stands; where a countersink or a standard's outline shows another, the
comment `detect` writes says so, at low confidence. A shoulder screw (`head: shoulder`, ISO 7379) takes the key its
thread sets, smaller than a cap screw's (an M6 on an 8 mm shoulder takes 4 mm);
`shoulder` in a name says so, and so does a plain head of ISO 7379's outline over its
shoulder (13 by 5.5 over 8 mm is an M6's); a shoulder drawn without its thread, or
with it at no size, is sized by ISO 7379's table.

A head word counts where it touches the noun (`lid_button_screw`), as elsewhere it may
describe something else (`button_panel_screw`); a drive word (`torx`, `hexalobular`,
`phillips`, `pozidriv`) can describe nothing else and counts anywhere
(`torx_lid_screw`), and so do `cross recessed` and `Type I`, ASME's name for a
Phillips recess (`Type I Cross Recessed Fillister Head Tapping Screw`). Beside an
ASME standard, a numbered size may be written bare, as Fusion writes it (`ANSI
B18.6.4 1-42 x 0.1875` is a #1, 3/16 long), where the pair is a thread the size comes
in (UNC, UNF, or B18.6.4's tapping threads). A name with ordinary words after its
fastener noun (`box_gland_vent`, `bolt_hole_cover`) is only a candidate: it is taken
when its solid shows a drive a tool fits (a hex, a hex socket, a cross), and otherwise passed over,
which every report lists, so a fastener is never missed without a word. Not a name
whose last word is a part's own noun (`nut_plate`, `gland_plate`, `screw_boss`,
`box_wall`): it says what the part is, so it isn't listed, though a solid showing a
drive is still taken (issue #75).

A name that is a thread and a length and nothing else (`M3x16`, `M3 x 16`,
`M3-0.5x16`, `M3x0.5x16`, `1/4-20x1`, `#4-40 x 1/2`), as CAD libraries and suppliers
name screws, is a screw candidate the same way: a stud, a rod or an insert is named
so as readily, so it is taken on a drive in its solid and passed over otherwise. A
bare size (`M3`) says nothing, and a name with a word of its own is about that word
(`spacer M4x10`, `M3x16 standoff`). A part named nothing a fastener is (`Part7`)
isn't checked, but one whose solid plainly looks like a fastener is listed as passed
over too (`NOTE passed over Part7: not named as a fastener, but its solid looks like
one: M3 screw, a 2.5 hex socket`): a hex socket its size's key goes into, or a cross,
in a head at one end of a shank of a standard size, or a nut's hex round a bore of
its size. So a model of unnamed screws doesn't pass without a word (issue #95).

A name is about its own phrase: a phrase in brackets or after `for` says what the
part goes with (`Nylon Washer (Thumbscrew)`, `Washer for M3 screw`), so a part whose
own noun isn't a fastener's is none, and isn't listed (issue #96).

A leadscrew, a ball screw, and the nut that runs on one (`Leadscrew Nut`, `Lead Screw
Nut`, `Ball Screw`, `T8 nut`, `Tr8x8 nut`, `trapezoidal nut`, `ACME nut`,
`anti-backlash nut`) move a part, and no tool turns them: passed over whatever the
solid shows, listed, and failing nothing (issue #117). `T8` says so of a nut only: a
`T8 screw` is a Torx screw as readily.

A set screw (`ISO 4026` to `4029`, `DIN 913` to `916`, `set screw`, `grub screw`) is
`head: set`: no head, a hex socket in one end of its thread, turned from that end
with the key its own standard gives (M3 1.5, M6 3, where a socket head cap screw takes
2.5 and 5), and backing out through its own tapped hole. A hex socket in a solid with
no head is a set screw whatever its name says. A thumb screw, a wing nut or a knurled
nut is turned by hand (`tool: hand`): no head is guessed for it, and its room is room
for fingers (below).

A hex drawn inside its nut standard's tolerance takes that spanner (an M8 nut at
12.8: ISO 4032 allows 12.73 to 13), the thread's own standard first where an inch and
a metric band overlap. A known thread keeps to its own system's tools: a hex drawn up
to 0.3 mm under its standard's band (an M8 nut at 12.6) takes that size, and the
report notes it (`NOTE nut: hex drawn undersize: ...`, and `notes` in the JSON); only
a hex exactly a size of the other system, and no size of its own, takes that, noted
too. A size from a band alone is a guess, which the name's size outranks, and a nut
takes the size of the bolt it runs on. A hex socket is drawn a little larger than
its key, as the standards allow (ISO 4762 draws a 2.5 mm key's 2.52 to 2.58, ASME
B18.3 a 5/32 in's to 0.1587 in): one drawn up to that most takes the key, and one
drawn up to 0.15 mm past it, loosely, takes it with a note (`NOTE screw: socket drawn
loose: ...`). Where no tool takes a hex, the reason names the one that fits nearest:
the smallest spanner that goes over it, or the largest key that goes into it.

A Torx head takes the size its thread's standard gives (M6 T30), unless its rule's
`across_flats:`, or its recess as drawn, gives the recess's point to point: then the
size whose ISO 10664 recess holds it (an M8 pan head drawn for T40, as some makers
sell them, where the standards say T45).

A Phillips head likewise takes the number its thread's standard gives (M4 PH2),
unless its cross's span across its wings, as drawn or as its rule's `across_flats:`,
sits in another number's range: the recess's m, its diameter at the head's face, in
ISO 7045, 7046, 7049 and 7050, types H and Z (PH0 1.6 to 2.1, PH1 2.5 to 3.2, PH2 3.9
to 5.2, PH3 6.2 to 6.9, PH4 8.5 to 10.1). Then the driver fits the cross drawn, and
the result says so (`cross drawn for PH1 (3.00 across its wings), where an M4's
standard gives PH2: taken as drawn`). A span between two ranges says nothing, and
the thread's number stands (issue #125).

A sidecar rule still describes a part outright, `across_flats:` gives a hex its
measured size (in mm, or by its name: `9/16in`), and `checks: {detect: false}` turns
detection off. A nut's is wider than its thread and its bore as drawn, or it is a
slip, and the nut is not covered, saying so (`its rule's across_flats: 1.3 is no hex
on its M8 thread, 8.00 across`): read as written, 1.3 for 13 came out held by a trap
that was its own bolt (issue #244). With every
fastener rule removed, the golden bench's described fasteners are all found with the
right kind and size, each screw with its rule's head, and its plates, blocks and
studs named for their cells are passed over.

`wrenchroom detect model.step > wrenchroom.yaml` writes what it found as a sidecar to
correct and keep: one rule per fastener, and above each a comment with how sure
detection was, what found it, the axis it resolved and how the part fares now. Where
the name says one head and the solid's drive shows another, the drive wins and the
comment says what the name said. A fastener found but not understood (a low-head
socket screw, say) is written commented out with its reason, for you to complete, and
so is a part passed over. Kept as written, the file reproduces every verdict.

## Which end a tool comes from

Each fastener's seat and axis come from its geometry. A screw is turned from its
head, which is its wide end: not the end with the larger flat face, which on a domed
head can be the tip's. A nut is turned from the end nothing sits against, its bolt not counted even
where it is drawn into the nut, as a bolt at its nominal diameter is in a nut bored at
the thread's minor; or, drawn off its seat with its washer left out, from the end with
the more room. A rule's `axis:` (`+x` to `-z`, or `[x, y, z]`, pointing to where the
tool comes from) settles it outright.

## How each tool is tried

Real tools against the real parts:

- **Hex and Torx keys**: driver straight in, short leg in, long leg in. Ball-end keys
  (in the `full` kit) are tried when no straight key gets in: the long leg leant up
  to 25 degrees off the axis, Bondhus' and Wiha's figure, every way round, in socket
  heads and shoulder screws only (a button or countersunk head's socket is barely
  deeper than the ball). A pass only a ball end reaches says so, as a ball end takes
  much less torque than a straight key.
- **Combination spanners**: the ring, then the open end from the side, each at full
  length and then stubby, in the sizes stubbies are sold: 6 to 32 mm and 1/4 to
  1-1/4 in. The lengths are makers', the longest of a few makers' standard series at
  each size. Each needs 30 degrees of free swing. A ring is closed, so it gets on
  along the axis: its way down, the ring's annulus from the hex up to its own
  thickness past the fastener's end and the end of whatever runs through it, must be
  clear (issue #121). Its handle comes down with it, on its own line, so the handle's
  way down must be clear too, at each angle the swing tries (issue #143). A cover over
  a nut closer than that, or a tube round it that the ring fits down and its handle
  doesn't, leaves the ring off, and the open end, from the side, is tried. What runs
  through a nut is its bolt, its pair; where it has none, whatever is in its bore,
  named or not (a stud, a threaded rod), as far as it runs on up the axis.
- **Sockets** on a ratchet, then on each stock extension.
- **Phillips and slotted drivers**.
- **Nut drivers** (in the `full` kit), tried last, straight in, where nothing that
  swings can get down to a nut.
- **By hand**, for a thumb screw, a wing nut, a knurled nut (`tool: hand`, which every
  kit has): fingers round its grip, its widest part, then a fingertip on its rim from
  any one side, as a thumb wheel is turned through a window. Each is tried in place,
  as a driver is.

A swing is tried at positions round the fastener, 15 degrees apart unless the sidecar
says (`checks: {step_deg: 5}`): so many free positions in a row are one step fewer of
swing. The sidecar's step is the one for every way of running the check, `check`,
`explain`, `tools --used` and the pytest plugin, so a model that needs a finer step
has it everywhere (issue #188); `--step-deg` on `check` and `explain` (`step_deg=` in
Python) outranks it for one run. The positions are spaced evenly round the circle, so
a step that doesn't divide 360 is taken as the nearest that does (20.5 as 18
positions, 20 apart), and an arc across 0 is worth what it spans (issue #185); a
report says the step asked for and what it came to. A finer step finds a narrower arc
and takes longer. A step is from 0.1 to 30 degrees, 30 being the arc a spanner has to
show, and any other is a usage error, or in the sidecar a config error (exit 2 both):
a wider one could never show a spanner with just its arc to turn, and with one
position for the whole circle, one free angle read as a full turn (issue #184).

A tool on a hex's flats needs the room the hex's own corners sweep as it turns, and a
socket the room for its wall round the hex. A part in that first room stops the hex
whatever grips it, which is said once, before any tool is tried (`the nut's corners
hit block as it turns`).

A nut whose corners, turning, meet one part on two opposite sides sits in a trap: a
hex pocket, or a slot its own width open to one side, as printed parts hold nuts. No
tool could turn it, and none needs to: it is held (`held by its trap in block`), as a
fixed thread is, from whichever end, and its screw must turn (issue #93). One drawn
into its trap is held all the same, and noted, a press fit being as likely as a
clash. A part on one side only stops the nut turning, and blocks it, as above.

A bolt's hex head in a hex pocket is the same joint the other way round, as printed
and moulded parts hold a bolt so it can be tightened from one side: the pocket holds
the head, and its nut must turn (issue #134). A joint whose two halves are both held,
a trapped head on a trapped nut, or a carriage bolt on one, has nothing in it to
turn and can never come apart: both fail (`nothing in the joint turns`).

A tool grips the hex where its flats are, not the part's widest region (a flange, or
a gland's dome), and a ring, socket or nut driver has to get on over whatever the
part has past its hex: a dome wider than their bore leaves only the open end, and the
report says so. A fastener is never in its own way (issue #221): `explain` says the
ring and socket don't get on (`doesn't get on: past its hex the part is 16.00
across`), so a nut drawn with its washer is blocked by whatever stops its open end,
and where nothing else is in the way (a rule's socket) that is the reason it fails.

A rule's `tool:` picks the one tool tried, and it must fit (issue #72): of the kind
the drive takes (a spanner, socket or nut driver on a hex; a hex key in a hex socket;
a Torx key in a Torx recess; the driver of the right tip), at a size the fastener
takes, either the one the unforced check would choose (a given hex, else the thread's
standard one) or the hex the solid shows. One that doesn't fit is not covered, and
says so (`its tool: spanner-10 is 10 across flats, but the nut (M8) takes 13`); where
the model's hex really is another size, `across_flats:` in the rule says so, and a
tool of the size it gives fits as written: 1/2 in on an M8 nut is not read back as
the nut's 13 drawn undersize (issue #237). A tool the tables don't hold says that
instead. `tool: hand` says the fastener is turned by
hand.

A fastener nothing turns, or whose free face can't be told, is measured against the
parts that stopped it, and a screw against what its way out meets: drawn into one, it
is a clash in the model, not covered, with the shared volume (`drawn into lid (96.1
mm^3): fix the model`), not a reach problem nor an order to take things apart in
(issue #94). A screw's whole head is measured, from its bearing face to its top,
whatever its profile: a button head's dome and a pan head's crown, not only the rim
under them, and a countersunk head's cone (issue #116). Of a nut or a gland, its hex
and its widest region, its body and flange, and from there on to its end on the
tool's side: a cap nut's dome, a nyloc's collar, a gland's dome (issue #123). Where
no tool found that end, both its ends covered, its bolt says which: its head is on
the side the nut bears on. A thread in a nut's bore is left out where the bore runs,
so a cap nut's dome is measured to its top. A set screw is
all thread: its core, inside its thread's minor diameter, is measured, and the ring
round it, drawn at the nominal in a hole drawn at the minor, isn't (issue #122). A
shank (a shoulder's too) or a stub in a tapped hole, or a bolt drawn at its nominal
diameter in a nut bored at its minor, is a thread, and its own bolt no clash. A clash
that stops nothing changes no verdict, and isn't looked for.

A fastener drawn twice, over itself (most of each one's volume in common), as a model
drawing two optional parts in place can have it, is one fault: said once, on the
first by name (`drawn twice: M3x8 SHCS is drawn over it (120.8 mm^3 in common): fix
the model`), and the other isn't checked again, nor counted. A name's length that
the solid disagrees with by more than half a millimetre or 5% (`M3x12` drawn 8 long)
is noted, and the solid's length, which the way out meets, is the one taken: under
the head for a socket, button or hex head, overall for a countersunk head or a set
screw. A Phillips or Torx head's length isn't compared, as its standard measures a
pan head under the head and a countersunk one overall, and the drive looks the same.

A name's thread size is noted the same way where the solid is drawn as another size
(issue #117): a screw named `M5x16 SHCS` and drawn as an M3, its 2.5 socket and its
3 mm shank both an M3's, is checked as the M3 it is drawn as, noted (`NOTE M5x16
SHCS: drawn as an M3 (3.00 shank, 2.50 socket), where its name says M5: taken as
drawn`), and detected at low confidence, the comment `detect` writes saying what the
name said. Likewise a nut
by its hex and its bore, and a screw with no hex or socket (a Phillips) by its shank
alone, which used to take its name's size and a driver that doesn't fit its cross. A
thread is drawn anywhere from its minor diameter (ISO 724's, on its coarse pitch) to
its nominal, and a nut's bore up to 1.15 of it, with clearance: drawn so, it could be
the name's size, and is quiet (a 2.9 shank on an M3, an M5 drawn at its minor). The
name still outranks a hex in a nut standard's band alone, a drive that fits two sizes,
and an insert's bore.

A shank drawn at no size, an M3's at 2.9 (on neither M3's 3 nor #4's 2.845), on a
screw with no hex gives the solid no size of its own. Where it is no thread of the
name's size, a Torx or cross recess sizes the screw by its standard, if that leaves one
size the shank could be the thread of, the name's own system first (issue #135): an M3
pan head Phillips named M5, its PH1 cross an M2.5's or an M3's, is `drawn as an M3
(2.90 shank, a PH1 cross), where its name says M5: taken as drawn`, and a T10 recess is
an M3's alone. Where nothing picks one size (a slot, a plain head, a recess two sizes
take), the name's is kept and the shank said: `drawn with a 2.90 shank, no M5's thread
(an M3's or an M3.5's): the name's M5 kept`. The name's own size is given a shank drawn
loose, up to 0.15 past its nominal (an M3's at 3.1), as a socket drawn loose is its
key's.

## Verdicts, and what decided them

Verdicts per fastener with every blocker named, led by the ones that decided it:
where a tool swings some of the arc it needs, the parts at each end of its best arc
(`explain` says `holds, best 15 of 30 deg, between post_a and post_b`), and with hand
room what stopped the hand along that arc.

A note many fasteners share (twenty nuts drawn undersize alike) is one line, naming
a few of them and how many more, as a failure's line does; the JSON keeps each
fastener's own (issue #75).

A failure's line names each part once and three at most, the one hit at the most
positions first, then how many more (`only holds, and it has no nut; best arc between
post_a and post_b`; `no room for a hand: the hand hits deck_plate, deck_guard, rail
and 18 more on its best arc`). The JSON (`blocked_by`, `deciding`), `explain` and
the 3D view list them all.

An overlap above noise but under the 0.05 mm^3 floor is a graze: not a hit, but when
one decides a verdict the report says so (`NOTE marginal: ... the tool grazing ...`,
and `grazes` in the JSON).

## Pairs, extraction and states

- **Pairs.** A nut that only holds passes through its turning bolt, and the other way
  round. Screws and nuts pair when their axes agree; the sidecar's `pairs:` forces a
  pair geometry wouldn't make.
- **Extraction.** A screw that turns but can't come out along its axis is `stuck`.
- **States.** A state takes parts off (`remove:`), or is another model of the same
  parts with the mechanism moved (`model:`), or is a bench of the build's, with only
  its parts there (`bench:`, [below](#build-order)), and may build on another (`base:`). A
  `model:` path is read as one beside the sidecar, as a path in a config file
  usually is, then beside the model if the sidecar's folder hasn't it (issue #73);
  an absolute one is taken as it is. One found nowhere is an error naming the state,
  the sidecar entry and where it was looked for. From Python a state's model, or a
  build step's, may be handed over as an assembly instead, under the name the sidecar
  has for it (issue #196): `check(main, config, models={"bench_lever-up.step":
  raised})` uses it as it is and looks for no file, so a build script checks its own
  shapes at each position with nothing written, and a part it draws as several solids
  is one part in every one of them. A name in `models` that no state or step has is
  refused, as a kit that doesn't exist is. A
  rule's `state:` says a fastener is reached in that state; `checks: {try_states:
  [...]}` retries failures in each state in turn, and says where a fastener passed.
  A state's model is the same parts, moved, and matched by name (issue #74): a
  fastener its model lacks isn't tried there, which fails the run (`state
  'lever-up': its model bench_lever-up.step has no part state_lever_screw (renamed?),
  so it wasn't tried there`), and a fastener whose own state it is is not covered,
  naming the model. Any other part name only one of the two models has is noted. It is
  parts that are matched, not their solids (issue #199): a part drawn as several
  solids is whole in a model from shapes and in pieces in one from STEP, and is the
  same part in both, so a run may hold a model of each. A fastener or a plug a state
  takes off isn't tried in it (issue #250): a screw can't be undone in a state it is
  off in already. A retry passes over such a state, and one whose own state takes it
  off (a rule's `state:`, or `default_state`) is not covered (`its own state
  'guard-off' takes it off (remove glob 'guard*'), so it can't be reached there`),
  which fails the run as a sidecar mistake does.
- **Narrowing.** `explain` and `check --only` narrow what is reported, not what is
  resolved: a fastener's pair is checked with it, so its verdict is the full run's.

## Fixed threads

`kind: insert`: a well nut, rivnut, threaded insert, cage, T-, press or weld nut holds
itself, like a carriage bolt. It is never given a tool and is reported as held, and
the screw into it is the one that must turn, and is told so when it can't
(`only holds, and it screws into a fixed thread (MB T-Nut:1), so it must turn`).
Detection knows them by name (`rivnut`, `threaded_insert`, `base_well_nut`; a word
before "nut" counts only if the solid shows no hex, so a nut deep in a well stays a
nut), and a nut whose solid shows no hex is not covered rather than given a spanner
that couldn't grip it. "Insert" alone may be a logo's inlay: with no thread size in
the name, no word such as threaded or heat-set, and no bore in the solid, it is
passed over, and the report says so. A tube pushed into a part is named an insert
too, as a printer's PTFE tube is, and has a bore: an insert is a tube, and passed
over, where its name says tube, liner or sleeve as well (`PTFE insert`, `bowden tube
insert`, `teflon liner insert`; `ptfe`, `pfte`, `teflon`, `tube`, `tubing`, `liner`,
`bowden`, `sleeve`) and gives no thread, or where it is named only as an insert and
its solid is more than six times as long as it is across, the longest threaded
insert a maker lists being 4.8 (issue #178). A thread size, or a word that says
threaded, keeps it a fixed thread (`tube clamp M3 insert`, `bowden clamp heat set
insert`), and a rule with `kind: insert` says so outright. Passed over, a tube is a
part like any other: drawn into the part it is pushed into, it is a clash, where an
insert set in is none. A fixed thread's size from its bore alone is a
guess (an M3 T-nut bored 2.8 is #4's size), and the screw into it outranks it, as a
nut's bolt does.

## Kits

A kit says which tools exist, and only those are tried (`--kit`; `wrenchroom tools
--kit NAME` lists them).

- `metric-home`, the default, is a home toolbox: hex keys 1.5 to 10 mm, combination
  spanners and 1/4" and 3/8" drive sockets 5.5 to 19 mm, Phillips 1 to 3 and slotted
  drivers.
- `imperial-home` is the same in inch sizes, as US home sets come: ASME B18.3 keys
  0.050 to 3/8 in, spanners 1/4 to 3/4 in, sockets 3/16 to 3/4 in.
- `full` holds every size the tables describe, both systems, its spanners and
  sockets running from 3.2 mm (an M1.6 nut's) to 50 mm for large cable glands (an
  M32 gland is commonly 41 across flats). It also has ISO 2936's 1.3 mm key and ASME
  B18.3's 0.035 in, Torx keys T6 to T40 (ISO 10664 sizes, swept like hex keys; a
  Torx head takes the size ISO 14579 and its kin give its thread, M6 T30), PH0 and PH4
  drivers (a Phillips head takes the number ISO 7045 and its kin give its thread: M8 and
  M10 PH4), ball-end keys 3 to 10 mm, and nut drivers 4 to 13 mm.

The tables run from M1.6 and #0: the screws, nuts and drives of printers, electronics
and small mechanisms. Where a standard has no such head, the reason says so (`ISO
7380-1 has no M2 button head`: button heads start at M3).

A fastener that needs a tool the kit lacks is not covered, and the reason names the
tool and the kits that have it (`needs spanner-24, which kit metric-home does not hold
(full has it)`).

A kit is taken whole, but the sidecar can add built-in tools to it by name (issue
#234): a metric machine with a few inch nuts takes `metric-home` and the 9/16 in
spanner and socket, not `full` and every tool there is, and still finds the fastener
that needs a tool the owner hasn't got.

```yaml
tools:
  - spanner-9/16in              # a built-in tool, as the tables have it
  - socket-9/16in
  - {name: shop-spanner-24, type: spanner, across_flats: 24, length: 300}
```

Each joins whichever kit is used and is tried as the kit's own (the sidecar's own
tools come after). A name that is no built-in tool is an error naming the nearest
(`'spaner-9/16in' is no built-in tool; the nearest: spanner-9/16in, ...`); one the kit
holds already is noted, not failed, as one sidecar may serve several kits (`tool
spanner-13: kit full holds it already`), and so is one no fastener in the model takes
(`tool spanner-9/16in, added to the kit: no fastener here takes a 9/16in spanner`).
The JSON's `kit_added` lists the tools added, the Markdown says them after the kit,
and `wrenchroom tools --config wrenchroom.yaml` lists them after the kit's own.

Inch tools carry their unit (`spanner-7/16in`), and inch fasteners (`#10`, `1/4`,
`3/4`; UNC and UNF alike) take their ASME tools: socket, button and flat heads
(B18.3), nuts (B18.2.2, B18.6.3) and hex heads (B18.2.1), which part ways with their
nuts at 7/16 and 9/16.

**Tapping screws** have sizes of their own (issue #142): ISO 1478's fourteen threads,
`ST1.5` to `ST9.5`, each as wide as its number at most (an ST2.2 is 2.10 to 2.24
across, an ST2.9 2.76 to 2.90). A tapping screw is sold by that size, and takes its
product standard's tool: the cross recess ISO 7049 and 7050 give it (ST2.2 PH0, ST2.9
PH1, ST3.5 to ST4.8 PH2, ST5.5 and ST6.3 PH3, ST8 and ST9.5 PH4), ISO 1479's hexagon
(3.2, 5, 5.5, 7, 8, 8, 10 and 13 across flats for ST2.2 to ST8), ISO 14585's
hexalobular socket (T10, T15, T20, T25, T25, T30 for ST2.9 to ST6.3). No standard
gives one a hex socket: its socket as drawn picks the key, or `across_flats:` does.

A name gives a tapping size as itself (`ST2.2x10`, `ST 4,2 x 16`), or as a machine
size beside a word that says tapping (`self tapping`, `self-tapping`, `selftapping`,
`tapping`, `sheet metal screw`, `Type AB`): sellers name a tapping
screw for the machine screw it stands in for, and an `M2 self tapping screw` is an
ST2.2, an M3 an ST2.9, an M3.5 an ST3.5, an M4 an ST4.2, an M5 an ST4.8, an M6 an ST6.3
(each the thread ISO 1478 gives the old number of that diameter). One named by its
thread's own diameter, `M2.9x9.5`, is the ST of that number. Its shank is then its
own thread's, drawn anywhere from its core to its major diameter, and nothing is
noted; with no size in its name, the tapping size its shank is drawn at. A shank that
is another tapping size's is taken as drawn and noted (`drawn as an ST3.5 (3.50
shank), where its name says ST2.9: taken as drawn`). In the sidecar, `size: ST3.5`.
An inch tapping screw is named by its gauge (`#6 x 1/2`), a machine screw's, and is
read as one: ASME B18.6.4's numbered sizes take the cross recesses B18.6.3's do.

Three gauges are sizes a name gives and no shank or hex is taken for (issue #165).
A `#7` and a `#14` are tapping and wood screws' alone, ASME B18.6.4's: a #7's thread
is 0.158 in across at most and 0.108 at its core and takes a No. 2 cross, a #14's
0.254 and 0.178 and a No. 3. A `#5` is a machine screw's, 5-40 and 5-44, with ASME
B18.3's keys (3/32 for a socket head, 5/64 for a button or flat head, 1/16 for a set
screw) and B18.6.3's 5/16 nut and No. 2 cross; but 3.175 across it sits where an M3
drawn a little full does, so a shank is never read as one: an M3 drawn 3.2 across
stays the M3 its name says. Any other number (`#9`, `#16`) is outside the tables,
and its screw not covered, which says so.

A screw that forms a machine thread is a machine screw by its size (issue #164). DIN
7500's thread-forming screws are for ISO metric threads: an M3 is 3.0 across, an M3
machine screw fits the hole after it, and its tool is an M3's. So `DIN 7500`,
`Taptite`, `trilobular` and `thread rolling` in a name keep its machine size, even
beside `self tapping`, which sellers call these too. `thread forming` alone is no
word for a tapping screw either: screws for metal by that name carry a machine
thread and screws for plastic a thread of their own, so `M3x8 thread forming screw`
is an M3. With a tapping size of its own in its name (`ST2.9x9.5 thread forming
screw`) or a word that says tapping, it is the tapping screw that says.

## Your own tools

Tools a kit doesn't have (a long-series or short-arm key, a shop-made spanner, a
thin-wall socket, a long screwdriver) go in the sidecar's `tools:` list, each by the
numbers the built-in tables hold for its kind, and swept the same way. They join
whatever kit is used: a fastener of their kind and size tries the kit's own tools
first, then the sidecar's, in its order, and a rule's `tool:` may name one.
`wrenchroom tools --config wrenchroom.yaml` lists them after the kit's own. A tool
the tables hold already goes in by its name ([Kits](#kits)): a custom tool named
like one (`spanner-1/2in`) is an error that says so.

```yaml
tools:
  - name: stubby-key-5          # the name reports give it; never a built-in's
    type: hex-key               # hex-key, torx-key, spanner, socket, nut-driver, driver
    across_flats: 5
    long: 60
    short: 20
  - name: shop-spanner-24
    type: spanner
    across_flats: 24
    length: 300                 # the head defaults to the built-in 24's
    ends: [ring]                # ring, open, or both (the default)
```

The kinds and their numbers, mm (optional ones, in brackets, default to the built-in
tool's for the size):

| Type | Numbers |
| --- | --- |
| `hex-key` | across_flats, long, short (across_corners) |
| `torx-key` | size, long, short (point_to_point) |
| `spanner` | across_flats, length (stubby, ends, head_thickness, ring_outer_radius, handle_width, open_width, open_thickness) |
| `socket` | across_flats (outer_radius, length) |
| `nut-driver` | across_flats (outer_radius, handle_radius, handle_length) |
| `driver` | tip (shaft_radius, shaft_length) |

An `across_flats:` is a number of mm or a size's name, as tools are named (`13`,
`9/16in`), so an inch tool needn't be written in mm. One within 0.005 mm of a size
the tables hold is that size, and has the built-in tool's numbers for it: 9/16 in
written 14.29 is 14.2875, and a 3/8 nut takes it. The tables' two closest sizes are
0.0125 apart, so no size written is two of them.

Anything else in an entry is an error, as elsewhere in the sidecar, and so is a key
whose short arm is longer than its long one (swapped, most likely). A tool of a kind
and size no fastener in the model takes, and no rule names, is noted (`tool
unused-key: no fastener here takes a 7 mm hex key`): written with the wrong size,
most often. One the kit's own tool beat to it is taken, and not noted. Where a
fastener is not covered and the sidecar has a tool it would try a little off its
size, within half a millimetre, the reason names it: `needs spanner-9/16in or
socket-9/16in, which kit metric-home does not hold (imperial-home and full have it);
the sidecar's ub-spanner is 14.4 across flats, not 14.2875 (9/16in)`.

## Room for a hand

`--hand-room`, or `checks: {hand_room: true}` in the sidecar: a hand of radius 35 mm
along each handle's last 90 mm, resting on it from the side the tool comes from, and
a fist round a driver's handle. Where the tool alone would turn and the hand can't
follow, the fastener is blocked, "no room for a hand", naming what the hand hit. Off
by default: the figures are not yet tuned against real hands, and L-key arms, turned
with the fingertips, get no hand. Every report ends by saying what it didn't check.

A fastener turned by hand is checked for its fingers whether or not hand room is: a
ring 12 mm thick round its grip and the fingers 25 mm over its end, leaving a nut's
bolt alone; or a fingertip 8 mm across reaching 30 mm out from its rim, level with
the grip's middle or resting on what the grip sits on. With hand room, the hand behind
the fingers must be clear too. These figures are untuned as well.

Hand room covers the fingers on a plug too: room to grip it, and a thumb to press its
latch ([Connectors](#connectors)).

## The sidecar's globs

A sidecar glob that matches nothing (a rule's parts or mates, an ignore, a state's
removal, `--only`) is reported and fails the run: that is how a renamed part hides. A
rule's `mates:` (parts that travel with the fastener and leave its scene, such as a
washer or a nyloc's separate dome) take globs like the rest. A later rule replaces an
earlier one, whole, for the parts both match, so a broad glob can set the family and
a narrow one, written out in full, the exception.

A glob names a part, and a part drawn as several solids goes whole (issue #198).
Read from STEP it is its largest solid, which keeps the name, and pieces numbered
after it (`cover#2`), names the model doesn't have. An ignore, a state's `remove:`, a
rule's `mates:`, an `allow:` pair and a build step's `add:` each take the pieces with
the part they name: `remove: [cover]` takes the cover off, all of it. A glob that
names a piece itself (`cover#2`) is that solid alone, and another part that only
shares the name, numbered the same way, is no piece. A fastener has no piece to name:
it is one part as it is checked, so a glob for `nut#2` names nothing there (issue
#210). And no report names a piece: what stands in a tool's way is the part
(`blocked_by: ["cover"]`, whichever of its solids are met), and the clash list tells
two parts' clash once, their solids' volumes together, as the same parts handed
over whole are told.

## Reports

A terminal table, JSON (`--json FILE`), Markdown for a CI job summary or a PR comment
(`--md FILE`), and the 3D view (`--html FILE`). Exit codes for CI: 0 pass, 1 a
fastener fails, 2 not covered or a config error. A FILE of `-` writes that report to
stdout instead and moves the table to stderr, so it can be piped: `--json - | jq`,
`--md - >> "$GITHUB_STEP_SUMMARY"`. Only one report can go to stdout; a file really
named `-` is `./-`.

The JSON and the Markdown say how the run was made: its kit, its engine and the step
its swings were tried at (`kit`, `engine` and `step_deg` in the JSON, one line under
the Markdown's summary). A coarser step finds less, so two reports compare only at
one step. `step_deg` is the step asked for, and `swing_positions` how many positions
round the circle it came to: 360 over that is how far apart they were, which is what
the arcs are counted in, so a step of 20.5 has 18, and its arcs are multiples of 20
(issue #192). The Markdown says the spacing, and the step asked for where that was
only near it (`swings tried every 20 deg (20.5 asked)`). An arc in the JSON
(`swing_deg`) is given to six figures, as the terminal prints it.

Names come from the model, so the terminal shows control characters written out and
the Markdown puts every name in a code span: a crafted part name can't steer a
terminal or post a link or an image in a comment.

The 3D view is one self-contained file that opens offline. The assembly is grey and
each fastener coloured by how it fared (green turns, blue held, amber passes only in
another state, red blocked or stuck, grey not covered). Click one, or pick it from the
list, to see every tool position that was tried, drawn translucent where the check put
it (orange where it hit something), with the parts in its way in magenta; a fastener
reached in another state is drawn in that state. `wrenchroom explain model.step NAME
--html f.html` writes the same view opened on one fastener, and `report.html#NAME`
opens any fastener directly. The page embeds three.js (r186, MIT) and its content
security policy lets it load nothing and run nothing but its own two scripts, so a
report of a private model can't send anything anywhere.

## The tools a model needs

`wrenchroom tools --used model.step` checks the model, with `--kit`, `--config` and
`--state` as `check` takes them and at the sidecar's step, and lists each tool its
fasteners were turned or held
with: one line per tool, how many fasteners need it, and why an unusual one is. It
exits 0 once the check has run; `check` is the one that fails a build. The JSON report
carries the same list as `tools_used`, the Markdown as a Tools section after its table,
and the 3D view in its panel.

- **One line per tool**, family by family (hex keys, ball-end keys, Torx keys,
  spanners, sockets, nut drivers, drivers, then the sidecar's own), smallest first. A
  stubby spanner is a line of its own: it is the tool a person reaches for.
- **Who counts.** A fastener that turns counts its tool, and so does one held (the
  nut of a joint whose bolt turns) and one stuck (a tool turns it; only its way out is
  in the way). A joint whose bolt and nut take the same tool needs two of it at once,
  and its line says so (`2 at once on a joint`).
- **Unusual** is defined, not guessed. A tool the default kit (`metric-home`) doesn't
  hold is `not in metric-home`. A tool only one or two fasteners need names them
  (`only clamp_bolt, clamp_nut`). A tool that is the only way to reach a fastener, where
  the kit's ordinary tool can't, names those: a ball end (`no straight key gets in at
  arm_pin`) and a stubby (`no full-length spanner swings at side_nut`). In the JSON
  these are `outside_default_kit`, `few` and `only_way`.
- **Apart.** Fasteners turned by hand are listed by name; those held by themselves
  or a trap need no tool; those blocked or not covered have no tool yet, and are
  counted, since `check` says why.
- **Blocked, once reached.** A blocked fastener is often blocked only as the model
  stands, before anything comes off, and its tool is known: the tools blocked
  fasteners would need once reached are a line of their own, each with how many need
  it, not counted as reached (issue #136). One that no fastener reached needs says
  so, and names them (`hex-key-1.5 x1 (only blocked fasteners need it: grub_screw)`),
  so it goes in the toolbox too. In the JSON, `blocked_tools`, each with
  `only_blocked`. A not-covered fastener has no tool to name.

Each tool's JSON entry also gives the states its fasteners were reached in (`null`
for the model as given).

## Clashes

`wrenchroom clashes model.step` lists every pair of parts drawn into each other,
anywhere in the model (M8). A model's own collision check often tests some pairs
only, the moving parts against the rest, and never a bracket against its own nut;
this tests them all. `check --clashes`, or `checks: {clashes: true}` in the sidecar,
adds the same list to `check`'s report, where each clash fails the run (exit 1). It
is off by default, as room for a hand is: a model drawn with shortcuts would fail
every run, and every report says it wasn't looked for.

- **A clash** is an overlap past the hit floor, 0.05 mm^3, the floor a tool's hit
  is held to. Every pair of parts whose boxes overlap is measured, and every clash
  told is measured exactly, or says it wasn't (below), so both engines tell the
  same ones to the same volume. The mesh engine rules out first the pairs its
  meshes are sure of.
- **A boolean's answer is held to the meshes** (issue #163). The boolean that
  measures an overlap exactly is OCCT's, and it fails without saying so. For two
  parts drawn far into each other it can come back empty, or with a piece of what
  they share, or with a solid inside out; for two that only touch, with the whole
  of the smaller. So its answer is compared with what the two parts' meshes share.
  Where the two differ by more than the floor and a factor of two, the solids
  themselves are asked, point by point: the meshes' overlap is real where points
  deep inside it, 0.02 mm or more from its surface, lie inside both solids. The
  boolean is then asked once more, each solid's faces merged first; failing that
  too, the clash is told on the meshes' figure, good to what a mesh is, and says so:
  `CLASH cowl_a into cowl_b  40502.7 mm^3  (measured on their meshes: the solids'
  boolean failed)`. Two faces drawn in one place, a shaft in a bore of its own
  radius, overlap on their meshes too, a few hundredths deep, and no point of that
  is inside both solids: no clash, as before. An overlap under 0.04 thick has no
  point deep enough to ask about, and there the boolean's answer stands. `--exact`
  measures the same way. Where the boolean gives what no solid could be and one of
  the two parts has no closed mesh, the pair can't be measured, and is said: `NOTE
  not measured, the solids' boolean failed and one has no closed mesh: a with b`.
- **Two parts drawn in one place, one a solid the boolean fails on, are not asked**
  (issue #179). A kit's model draws the options of one part over each other, each
  sharing nearly all of itself with the next, and of such a pair OCCT's boolean is
  slow and comes back with what no solid could be: three cowlings took 21 of a
  model's 35 seconds, for answers set aside. So where two parts' closed meshes
  share more than half of each one's volume, and one of the two is invalid as
  exported, or is one a clash's boolean has already failed on in the run, the
  boolean isn't asked. What the solids bear out of the meshes' overlap is the
  measure from the start, as it was in the end, and the clash says so: `CLASH
  cowl_a into cowl_b  40502.7 mm^3  (measured on their meshes: drawn in one place,
  and one is a solid the boolean fails on)`. Every other pair is asked as ever: two
  sound solids in one place, a fastener drawn twice, and an invalid part's clash
  with any part not drawn in its place.
- **A fastener is measured past its thread**, as a fastener drawn into a part is
  (issue #63): a screw's head, a nut's body less its bore's thread, an insert all
  of it but its bore's thread, a well nut's or a rivnut's body as well as its
  flange (issue #255). A screw in a
  hole drawn at its tap drill or its minor diameter, a bolt in a nut bored at its
  minor, is no clash. Nor is a fastener with its pair, its `mates` or its own
  pieces, or an ignored part (`--with-ignored` measures those too). Its pair is the
  whole part: a bolt drawn as several solids is one part, all of it (issues #210,
  #208). A fastener not
  understood (no axis) can't be measured past its thread, so it is left out, and
  said.
- **The list and the verdicts agree, to the volume** (issue #156). A fastener is
  measured to the end `check` comes at it from: a screw's whole head, which its
  solid says, a dome, a crown or a countersunk cone and all; a nut to its free end,
  which the parts round it say, its bolt where both its ends are covered. So a
  verdict's `drawn into lid (96.1 mm^3)` is the list's `CLASH nut into lid  96.1
  mm^3`. One fastener drawn twice is told whole, threads and all, as its verdict
  tells it (`CLASH M3x8 into M3x12  120.8 mm^3  (one fastener drawn twice)`), the
  later by name into the first. The list has more than the verdicts do: a clash
  that stops no tool changes no verdict, and only the list says it.
- **An insert set into its part is no clash** (issue #158). A heat-set insert goes
  into a hole drawn smaller than its knurl, so overlapping the part it is melted
  into is what it is drawn to do; so does a press nut or a rivnut. Each is counted
  apart and fails nothing (`NOTE 26 inserts set into their parts, no clashes`), and
  `wrenchroom clashes --with-inserts` lists them, a `SET` line each. An insert is
  set into a part that is round its middle and takes up no more than 0.3 of the
  insert's own cylinder along the length the two share: a hole 0.84 of the insert
  across, or more. A flanged insert, a well nut, a rivnut or a press nut, goes
  through a panel up to its flange: the part round its body and against its flange
  (to 0.05 mm) is the one it is set into, however thin, though it is nowhere near
  the insert's middle (issue #255). Makers' holes are 0.86 to 0.93 of their
  inserts, inch and metric (4.0 for a 4.6 M3, 4.4 for a 5.0, 10.2 for an 11.1 M8;
  PEM's 0.158 in for a 0.179 `#4-40`). It is still a clash where the part is
  over one end of it only (the next part along, drawn into its face), where the
  other is a fastener, and where the part takes up more: a hole drawn for the screw
  alone is 0.68 to 0.81 of an insert, and reads `deeper than a knurl: no hole drawn
  for the insert?`. An insert in two parts drawn in one place, two options of one
  part, is set into both. No sidecar entry is needed; `allow:` still works. One
  maker's inch table (issue #167) gives holes 0.74 to 0.78 of the insert for `#4` to
  `#10`, 0.01 to 0.05 in under every other maker's for the same threads: an insert drawn to
  it reads as that clash, and `allow:` is the way to say it is meant.
- **`allow:`** in the sidecar names pairs meant to overlap, as pairs of part globs,
  either way round: `allow: [[shaft_*, bearing_*], [hub_*, tire_*]]`. A glob that
  names no part fails the run (exit 2), as a rule's does.
- **Hints**, not verdicts, for two shortcuts: a gland or grommet drawn into a part
  named like a cable (`a gland and its cable: drawn without a bore?`), and a press
  fit, an overlap a few hundredths thick (`a press fit, 0.03 deep? allow it in the
  sidecar`: its volume over half its surface, which is how thick a thin shell is).
  A nut or a hex head drawn into the trap that holds it is a clash, said as
  `check` notes it on the fastener (`its trap: a press fit, or a clash to fix`).
  And one for a fault: `one fastener drawn twice`.
- **States.** A state with a model of its own (a lever raised) is looked in too,
  and a clash the model as given doesn't have is said with its state
  (`CLASH lever into wall  16.0 mm^3  in state lever-up`). A state that only takes
  parts away can't add one. A clash is two parts', by their own names however a model
  draws them, so one model from shapes and another read from STEP tell it alike, and
  a pair the model as given has clashing is not said again for a state (issues #209,
  #210).

The terminal says each as `CLASH first into second  volume`, the first the part
drawn into the other: a fastener, else the smaller. The JSON's `clashes` gives the
pairs, their volumes, a point in each overlap (the middle of its box), the state, the
hint, `by_meshes` (true where it was measured on the meshes) and `unasked` (true where
the boolean wasn't asked); under `set_in`, the
inserts set into their parts, the same way; and under `unsure`, the pairs not measured;
`wrenchroom clashes --json` and `--md` write the same alone. The 3D view
(`check --clashes --html`) lists them in its panel: choosing one draws its two parts
see-through and the overlap itself in red, over them, in the state's own model where
it has one (`report.html#clash:0` opens on the first).

## Build order

`check` answers whether the finished machine can be serviced: every fastener in the
model as drawn, or in a state with parts off. A sidecar's `build:` asks whether it can
be built (M8): the steps in order, each adding parts, and each fastener checked in the
step that adds it, among the parts added by then.

```yaml
build:
  - step: frame
    add: ["frame_*", "rail_*", "frame_bolt_*", "frame_nut_*"]
  - step: motors
    add: ["motor_*"]
    except: ["motor_bracket_screw_*"]   # bolted on at the cover step
  - step: cover
    add: [cover, "cover_screw_*", "motor_bracket_screw_*"]
    model: build_lever-up.step     # the mechanism as it sits during this step
  - step: rest
    add: ["*"]                     # every part no other step adds
```

- **The steps.** Every part is added by one step exactly, a part drawn as several
  solids with its first. A part no step adds, or one two steps add, is a sidecar
  mistake: the run says which (`WARN build: no step adds 2 parts: ...`, `WARN build:
  steps frame and motors each add 1 part: ...`), doesn't check the build, and exits
  2. `add: ["*"]`, in one step only, takes every part no other step adds. An ignored
  part need not be added. An `add:` glob that names no part is a renamed part, as an
  unmatched rule is, and fails the run too.
- **All but a few.** A step's `except:` leaves out of it parts its `add:` names, so a
  step that is every `motor_` part but the screws bolting the motors on later is two
  globs, not one per part kept in. A step adds what its `add:` names and its
  `except:` doesn't (the catch-all, the rest so), and every part being added once is
  counted after that. An `except:` glob naming none of the parts its step's `add:`
  names is a mistake, as an unmatched `add:` glob is, and fails the run (`WARN build:
  step 'motors': except glob 'motor_bracket_scew_*' matched none of its add parts
  (renamed part?)`).
- **On the bench.** Much of a machine is put together off it: a drive built on the
  bench and lowered on, a box's glands fitted before the box is mounted. A step's
  `bench:` says so (issue #235):

  ```yaml
  build:
    - step: frame
      add: ["frame_*"]
    - step: left drive
      bench: drives
      add: ["left_*"]
    - step: right drive
      bench: drives                # the same bench: it has the left drive's parts
      add: ["right_*"]
    - step: drives on
      add: ["drive_bolt_*"]        # in the machine: both drives are in, fitted
  ```

  A step on a bench is checked among its own parts and those of the earlier steps on
  the same bench, as they are drawn, and no others: the machine isn't there. Every
  later step in the machine has them, carried over and fitted. With `model:` too, the
  bench's parts are as that model draws them, and the machine's parts in it are left
  out; those it lacks aren't noted. A joint is made where both its members are: a nut
  put on at a bench step whose bolt went in in the machine, or on another bench, is
  not covered (`added on bench nuts, where its partner bolt (added in first, in the
  machine) isn't: a joint is made where both its members are`), which fails the run
  as a sidecar mistake does. The terminal's step line, the JSON's step (`bench`) and
  the Markdown say which bench a step was on.
- **In service, on the bench.** Some fasteners are only ever seen to with a part off
  the machine: the screws on the inside of a cover, a drive's that face the frame. A
  state's `bench:` names a bench of the build's, and the state is that bench (issue
  #249):

  ```yaml
  build:
    - step: frame
      add: ["frame_*"]
    - step: drive
      bench: drives
      add: ["drive_*", motor]
    - step: drive on
      add: ["*"]
  states:
    drive-bench: {bench: drives}                  # the drive as built, and no machine
    motor-off: {bench: drives, remove: [motor]}
  checks:
    try_states: [drive-bench, motor-off]
  ```

  Its scene is the parts the build's steps on that bench add, as the last of those
  steps has them (its `model:`, else as drawn), and no others: the machine isn't there.
  A part only that model has (a stand) stays. A fastener or a plug the bench hasn't
  isn't tried there, as one a state takes off isn't: a retry passes over the state,
  and one whose own state it is is not covered (`its own state 'drive-bench' is on
  bench drives, and no step on that bench adds it`). `remove:` and `base:` combine
  with it as anywhere, a `bench:` up a state's chain is its own, and a state's own
  `model:`, or one up its chain, outranks its bench's. A state's model lacking one of
  its bench's parts is noted, and the machine's parts it lacks aren't. A bench no build
  step is on is an error naming the nearest (`states[s]: bench 'drive' is no build
  step's bench; the nearest: drives`), and so is a state on a bench with no `build:`.
- **A step's scene** is every part added by then, the step's own included, as they
  go on before their fasteners, and none of the later steps'. A step's `model:` is
  read as a state's is (beside the sidecar, then beside the model, or given as an
  assembly from Python) and matched by name: in it, the later steps' parts are left
  out, each with its pieces, and a part only it has (a jig) stays. One it lacks of the
  parts added by then is noted.
- **Goes in, and turns.** A fastener passes in its step when a tool turns it, or
  holds it while its partner turns, as in `check`, and a screw's way in is clear: a
  screw whose way out is blocked by a part added by then can't have gone in, and is
  `stuck` in the build (`its way in is blocked: rail_b (added in frame)`). Its way
  out in service is the states' to answer.
- **Joints** are checked in the step their last member arrives in. A bolt put in
  before its nut need only go in then: its tool holds it, at least, and its way in is
  clear; once the nut is in, the joint is checked as in `check`, and a FAIL line says
  both steps (`FAIL cover: frame_bolt_2 (added in frame) ...`). A nut put in before its
  bolt is held by nothing till then, unless it sits in a trap (issue #93) or is a
  fixed thread: it is not covered (`put in before its bolt frame_bolt_2 (added in
  cover), held by nothing till then`), which fails the run as a sidecar mistake does.

The build and the service check are independent, and the report says both: a screw
buried by a part put on after it passes the build and fails service, unless a state
takes that part off; one put in after the part over it, which a state takes off for
service, passes service and fails the build. A failure in the build fails the run
(exit 1). The terminal gives a line per step, counting the fasteners it adds by how
they fared, and a `FAIL step: name` line for each that fails; the JSON's `build` has
the steps, the parts each adds, and each fastener's result with `step` (the step that
adds it) and `checked_in` (where its verdict was reached); the Markdown a row per step
and the failures; `explain` adds a line (`in the build: added in frame, turns with
hex-key-5, driver straight in`). Whether a part itself fits in at its step is not
checked, which every report with a build says. The 3D view doesn't show the steps
yet.

## Connectors

A design serviced by unplugging things (a sealed box with leads, a motor on a plug, a
battery on a quick-disconnect) needs each plug to come off (M9). A plug comes off by a
straight pull out of its receptacle, not a turn, and `check` checks each one the
sidecar's `connectors:` names, or whose name is about a plug.

```yaml
connectors:
  - parts: "motor_plug_*"
    axis: auto                 # or +z style, or [x, y, z]: out of its receptacle
    travel: auto               # or mm: how far it must come to be free
    receptacle: "motor_jack_*" # optional: what it plugs into, where the geometry can't tell
    mates: ["motor_cable_*"]   # its cable comes with it
    grip: pinch                # pinch (two fingers either side) or hand (a fist round it)
    latch: +y                  # optional: the side its release is pressed from
```

- **Its receptacle** is the part it plugs into: of the parts it touches, the one that
  holds it in the most of the directions its faces face (a header's shroud holds it in
  five; a board it rests on, or a neighbour beside it, in one). A flat face faces one
  way; a round face, a cylinder or a cone, faces along its axis and every way round it,
  and two ways square to the axis, at right angles and each both ways, stand for those,
  so a round shroud holds a round plug in five as a square one holds a square plug
  (issue #222).
  Touching nothing, only resting against parts, or held alike by two, it is not
  covered, and the reason says what to give (`receptacle:`, or `axis:` and `travel:`).
  A receptacle drawn as several solids, a housing in two halves or a header and its
  pins, is one receptacle (issue #200): its solids hold the plug together,
  `receptacle:` names them all by the part's name, and the report names the part once.
- **Its pull axis** is the one of those directions its receptacle leaves it free to
  move in. Free in none, or in several (a slot open at its end as well as its top), it
  is not covered, naming them, asking for `axis:`; an `axis:` that runs into its
  receptacle is said too. A plug drawn into its receptacle (pins in their sockets) is
  free the way moving adds no overlap. A round plug's two ways across stand for every
  way round it, but an opening at its receptacle's side faces its own way: the
  receptacle's flat faces near the plug, square to its axis, are probed too, each
  one's normal and the way along it, so an opening off the model's axes is asked about
  as one along them is (issue #227).
- **Its travel** is how far it must move along the axis to be out of its receptacle,
  plus 3 mm, to 0.1 mm: out once the receptacle holds it in none of the ways across the
  axis it held it in, where it could be taken off sideways. A plug drawn with room
  round it, as most are, or tapered, is as deep in as one drawn to fit (issue #225).
- **Its pull path** is its own solid moved along the axis by its travel, tested against
  every part but its receptacle, its pieces, its `mates` and the ignored parts: a part
  in the way leaves it `stuck`, named. A part in its way that is named like a cable
  (cable, wire, lead, harness, cord) and touches it is its own cable, as likely as
  not, drawn leaving its back and named in no rule: the reason asks (`FAIL plug
  stuck  motor_cable (its own cable? name it in mates:)`). A plug already drawn into
  another part is not covered: its cable, if that is what it is, belongs in its
  `mates`.
- **Fingers**, with hand room on (`--hand-room`, `checks: {hand_room: true}`), as the
  hand on a handle: for `pinch`, two fingers 8 mm round along its sides, from past its
  receptacle to 25 mm beyond its end, tried every 15 deg round it, any one position
  clear gripping it; for `hand`, a fist standing 30 mm out from it all round, 90 long.
  None clear is `no grip`. With `latch:`, a thumb 9 mm round and 40 long, out from the
  plug's surface on that side, halfway up what stands out of its receptacle or a
  thumb's radius clear of it, must be clear: else `no latch access`. Untuned figures,
  off by default, as room for a hand is.
- **States** apply as for fasteners: a rule's `state:`, the default state, then each
  of `try_states` until it comes off.

A name is about a plug when "plug" is the noun it is about, wherever it stands (issue
#157): last, as a part is named in a sentence (`xt60_plug`, `Motor Plug`), or first,
as code names a part by its kind (`plug_motor`, `plug_battery_main`, `Plug - Motor`,
`PLUG_FAN`), whatever number, letter, side or version follows it or is run onto it
(`fan plug 2`, `motor_plug_left`, `plug2`, `fan_plug.001`). Not where a word says it
is turned or pressed in: `drain`, `oil`, `fill`, `filler`, `spark`, `threaded`,
`screw` or `blanking` before it (`oil drain plug`), or all that follows it
(`plug_drain`); that is no connector at all. Such a word just before `terminal` is
about the terminal (issue #166): a `screw terminal plug` pulls off its header with
its wires still screwed in, and is a plug. A part checked as a plug is not also
noted as a fastener passed over for the `screw` in its name.

A connector family's code (XT30, XT60, XT90, Deutsch DT and DTP part numbers) or a
connector word (connector, header, jack, receptacle, JST, Deutsch) says nothing of
which half comes off, and most such parts in a model are the halves soldered to a
board: such a part is listed, not checked, until the sidecar names it (`NOTE 62 parts
named like connectors, not checked: ...`), and every report counts them under not
checked. So is a part named for a plug and for another thing a plug has, sits in or is
held by (`plug_cover`, `plug_header`, `motor_plug_holder`, `plug_motor_cable`): most
likely that other thing, but the words that say so are a list, not a dictionary, and
a plug passed over without a word is a plug never pulled. A part that is a checked
plug's receptacle isn't listed. `socket` alone is a screw head, never a connector word.

The terminal gives the counts (`3 connectors: 2 unplug, 1 stuck, 0 not covered`, with
the fingers' counts where they were checked) and a `FAIL name  verdict  what` line for
each that doesn't come off; a stuck plug, no grip or no latch access exits 1, a plug
not covered or a `connectors:` glob naming nothing exits 2. The JSON's `connectors`
has each plug's receptacle, axis, travel, what was in its way, its grip and latch, and
the parts named like connectors; the Markdown a table of the failures. The 3D view
colours each plug by how it fared and lists them in its panel; choosing one
(`report.html#plug:0` opens on the first) draws it at the end of its pull, orange
where it hits something, what stopped it magenta, its receptacle as it is, and, with
hand room, the fingers and thumb as tried. A plug's ring turned before it is pulled
(M8 and M12 circular connectors) waits with those families.

## Collision engines and speed

Collision checks run on meshes: each part tessellated once (0.2 mm), tools meshed
from their primitives, overlap volumes from manifold3d. The mesh engine decides alone
only beyond doubt (a hit whose overlap stays over the floor with the mesh's possible
error taken off, a clear wider than a part's mesh can stray) and asks the exact
engine, OCP boolean intersections on the B-rep, about the rest, so the two agree, a
key grazing a face included. `--exact` uses the exact engine throughout, slower. Both
engines give the golden bench the same report, field for field. A mesh's possible
error is each face's own: one face the tessellator met its tolerance poorly on leaves
the rest of the part sure.

A boolean is no surer for being exact: OCCT's comes back empty for some solids drawn
well into each other, and says nothing of it (issues #163 and #169). So under
`--exact` a tool its booleans leave short of a hit is held to what its meshes and
the part's share, as two parts' clash is: where the two differ by more than the
floor and a factor of two, the solids are asked point by point, and what they bear
out being past the floor, the tool is into the part. A plug drawn into its
receptacle is measured the same way. The mesh engine's own referee is not held to
them: it is asked only where the meshes couldn't be sure.

Real CAD doesn't always tessellate into a closed solid. A part that won't is mended
first: a face OCP won't mesh (a maker's countersink, its seam at an odd parameter) is
split, and a hole up to 2 mm across, where neighbouring faces' edges didn't meet, is
filled. One that still won't close (an open shell, a broken export) is left to the
exact engine, but only a tool at its surface costs a boolean; the rest is wholly
inside it or out, which one point tells. Every report says which parts that was, and
which parts are invalid B-reps as exported, whose collisions are approximate (`NOTE 1
part didn't mesh into a closed solid ...`, and `engine_notes` in the JSON).

The golden bench scaled to over 500 fasteners is read and checked with the full kit
in under 15 s on a laptop, the target. Its graze cells, deliberate worst cases in
which the exact engine decides every position of a key grazing all the way round, are
kept out of that figure and timed apart. The bench is dense with fasteners that fail,
and a failing one tries every tool it has: open ends, and ball-end keys leant every
way round, cost most of that.

## Standards

Dimension tables cite their standards (ISO 2936, 4762, 7380-1, 10642, 4032, 4017,
7379, 7045, 10664, 14579; ASME B18.3, B18.2.1, B18.2.2, B18.6.3) with the date checked;
approximations are labelled as such. `wrenchroom tools --kit NAME` prints each table
with its citation.

## The golden bench

A golden bench of generated cells with hand-worked truth gates every change, on both
engines; its whole-report snapshot is byte-identical across Linux and macOS, 3.13 and
3.14. See [Development](../README.md#development).
