MT temp brain dump

1) build a simple tile map, we want to go from start to end of a map. It's not a maze, for now just look for the 'shot' :1 eve
2) develop to move forwards (towards the player) :1 eve
3) player shots and modification of the computer if it wants to evade (if he can shoot, player can shoot back) :1 eve
= this should give us 'move into range, shoot and immediately move out of range' behaviour
4) produce simple proof of concept to send to Adam :1 eve


https://dotnetcoretutorials.com/a-search-pathfinding-algorithm-in-c/?expand_article=1  

https://gigi.nullneuron.net/gigilabs/a-pathfinding-example-in-c/#:~:text=The%20A*%20pathfinding%20algorithm%20is,illustrates%20the%20algorithm%20pretty%20nicely.  

https://www.kodeco.com/3016-introduction-to-a-pathfinding  

need an A* type route finder, to work out if there is a shot 'on', and to decide which direction to go in.
A shot is on if we can calculate the path (with bounces) and we reach the target within a couple of steps of it
(this will allow us to see the computer trying to hit the target with a correctly-aimed, but slightly short, shot)
we need to store that we have taken a shot in a given direction, with the 2 tanks in a given position, so that we don't keep
trying the shot. A missed shot won't get tried again from the same position, in the same direction, until the player's position has changed or the tilemap has changed (destroyed power up etc).

powerups:
smart shell (can't hurt powerups or own tanks)
rubber armour - shells will bounce, degrading the armour (so a certain number of bounces and then it's gone)
stealth armour - reduces distance at which you can see the opponent (if they have the powerup)
helicopters dropping power ups
helicopters can fly over all terrain so they just go in a vertical/horizontal line across everything
helicopters cant be shot (!)



in order to move around we are going to want to do collision detection with edges, rather than round-up positions on to a grid
we can have a width of a shell (lets say a single unit, where a tank might be 8 units wide and 12 long eg)
we still need to transpose a grid over the play area for the purposes of the a* routine and tiles themselves

ultimately we will want a fog of war/ distance limiting feature adding, so things like shot range need to be variable
we may want to add variety to weapons and rate of fire later too, possibly related to power-ups than can be seeded and entered onto the map
if power-ups get struck by a shot, they are destroyed, so an emergent tactic is to grab a powerup and then shoot out the other ones to hamper your opponent
(would be great to get the computer doing this too, so locating remote power ups that are nearer the player than the computer would be cool)



ultimately, a networking facility could be adapted (would we use azure? how to make a networked version of the game)
can we find a book about writing network games/some kind of reference? We want to share events (movements, shots) and then have some periodic resync
(both positions, all elements etc) some kind of socket connection to an app in azure, and it brokering between connections. This might give us a framework
for 3 and 4 player games (etc) - so 


lovely extra feature would be destroyable landscape (with right kind of ammo, later levels) or different kinds of landscape, some can be destroyed 

tile maps for the basic landscape, some means of Adam editing maps and blocks for the map construction

begin with it all being on-screen (no scrolling). We can look at cameras and a wider play area later (ideally twice-size in each direction)

future feature would be more than 1 enemy tank, spawning from positions next to each other (so we'd need some random element to start them spreading out)
and then tanks coming in from the edges of the map


Would this work as MillCabin content? (at least, blogging about sprites and stuff)
1 post about setting up (Mac & Windows)
1 post about how to make it work in VS Code on Mac? Would this be true for Linux too?
1 post about sprites, 1 for scenes and transition stuff
