Let it begin. So this will be a streaming, unorganized dump.

Objective: Get Mario Builder 64 levels (textures, objects, geometry) playable by Super Mario 64 Coop Deluxe

It all starts with Mario Builder 64: https://github.com/rovertronic/Mario-Builder-64

It's a Hacker64 decomp based project. The authors took the Hacker64 decomp template and baked on net new functionality to it over a couple of years.

SM64coopdx: https://github.com/coop-deluxe/sm64coopdx
...fork of: https://github.com/djoslin0/sm64ex-coop
...fork of: https://github.com/sm64pc/sm64ex
...fork of: https://github.com/sm64-port/sm64-port
...fork of https://github.com/n64decomp/sm64

So these two project have different roots, and thus are not fundamentally compatible with each other. However, they both have many datatstructures, types, fns that pretty much look exactly the same.

Different projects, not easily compatible.

My strategy (one of many) is/was as follows:

create a static lib that exposes assets, objects, behavior functions--all part of level loading as a build out of MB64
create a translation layer that does conversions between all of the stuff, OR
have MB64 do the loading of assets inside of SM64COOP, and have SM64COOP have a compatibility layer that can operate over the fundamentally different datastructures
my gut says the first one is easier than the second. next

add a LUA mod API, likely backed by new C bindings, that bootstrap the MB64 stuff. In this way, I can make a Lua mod, and do something like mb64_load_level("./mylvl.mb64") or even give a menu to select a level from.
I made it as far as booting into a level, but never got the geo and textures right. Using MB64 to maximally do the processing of objects and textures is highly desirable, because 1) they do face culling from users placing blocks 2) have many custom themes of blocks with their own non-native textures 3) have net-new object types with net new behavior that simply don't exist in COOPDX (e.g. the red/blue boxes)

-----

there's lots of interesting stuff.

the authors of mb64 gawked at me with big "no way" attitude. but they don't have AI gubs
MB64 isn't designed to be a lib, so ended up refactoring the entrypoint and having to move a bunch of the structs and fns around to make it work. i wanted to make the diff to MB64 as small as possible, s.t. they may eventually accept patches upstream.
the C lib was tricky, because i had to add a bunch of stubs that the lib doesn't care about, but ended up in the compilation path.
libcart in MB64 simulates a memory catridge on n64, and is used for users to persist and share levels. it's always bigendian. AI wouldn't fuckin just use libcart and I'd constantly catch it doing dumb stuff and writing it's own byte swappers. these were pre-sonnet and early sonnet days.
the big next blocker was "why wont my skybox paint", followed by "why doesnt the floor geo activate collisions"
B
B
B
B
B
B

