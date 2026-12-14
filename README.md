# WebRTC Games

Multiplayer browser games. Each one is a single HTML file with no assets and no game server: graphics, sound and music are generated in code, and players connect to each other directly over WebRTC.

| Game | Play | What it is |
|---|---|---|
| **Wobble Rush** | **▶ https://stekhub.github.io/webrtc-games/** | Wobbly obstacle races with googly-eyed monsters, in five versions: one by each Claude model and one by Qwen. Plus Wobble Rush Deluxe, with nine courses and bots. Best with a controller. |
| **Instagib Duel** | **▶ https://stekhub.github.io/webrtc-games/instagib-duel/** | A fast one-hit-kill arena shooter for up to 6 players. Mouse and keyboard. |
| **Moonquiver** | **▶ https://stekhub.github.io/webrtc-games/moonquiver/** | A 2D archery brawler for up to 6 players. Three arrows, one hit kills. Keyboard or controller. |
| **Starblade** | **▶ https://stekhub.github.io/webrtc-games/starblade/** | A third-person laser sword duel for up to 6 players. Three styles, directional slashes, blocks and blade locks. Mouse and keyboard. |
| **Galewing** | **▶ https://stekhub.github.io/webrtc-games/galewing/** | Arcade dogfights in the eye of a storm for up to 8 pilots. Guns, lock-on missiles, three airframes, two modes. Mouse and keyboard. |
| **Orbweaver** | **▶ https://stekhub.github.io/webrtc-games/orbweaver/** | Light-wall racing around a tiny planet for up to 8 riders. Jumps, wall grinding, pickups, three planets, two modes. Keyboard or controller. |
| **Slicepunk** | **▶ https://stekhub.github.io/webrtc-games/slicepunk/** | A 3D platformer crossed with an energy-blade duel for up to 6 players. The right stick is your blade, and bodies are cut exactly where it passes. Best with a controller. |

All of them work the same way online: press **Play online** and you land in a lobby with everyone else who is playing. The first player in becomes the host, and a match starts on its own once a second player joins.

---

## Wobble Rush: one brief, five models

Four Claude models and one Qwen model each got the same brief and built their own version: a party obstacle race with googly-eyed monsters, chained triple jumps (a normal jump, a bigger one when you jump again on landing, then a somersault), controller support, and peer-to-peer multiplayer using Instagib Duel's menus and lobby code as a reference. No assets: everything generated in code, in a single HTML file.

[The Wobble Rush page](https://stekhub.github.io/webrtc-games/) lets you pick a version:

| Version | Model | File | Size | Players |
|---|---|---|---|---|
| [**Wobble Rush**](https://stekhub.github.io/webrtc-games/wobble-rush/index-fable-5.2.html) | Claude Fable 5.2 | [`index-fable-5.2.html`](wobble-rush/index-fable-5.2.html) | 136 KB | up to 8 |
| [**Googly Gauntlet**](https://stekhub.github.io/webrtc-games/wobble-rush/index-opus-5.5.html) | Claude Opus 5.5 | [`index-opus-5.5.html`](wobble-rush/index-opus-5.5.html) | 163 KB | up to 8 |
| [**Googly Dash**](https://stekhub.github.io/webrtc-games/wobble-rush/index-sonnet-5.5.html) | Claude Sonnet 5.5 | [`index-sonnet-5.5.html`](wobble-rush/index-sonnet-5.5.html) | 120 KB | up to 6 |
| [**Googly Dash**](https://stekhub.github.io/webrtc-games/wobble-rush/index-haiku-5.5.html) | Claude Haiku 5.5 | [`index-haiku-5.5.html`](wobble-rush/index-haiku-5.5.html) | 73 KB | up to 6 |
| [**Wobble Rush**](https://stekhub.github.io/webrtc-games/wobble-rush/index-qwen-4-35B-A3B-UD-Q4_K_XL.html) | Qwen 4 35B-A3B (UD-Q4_K_XL quantization) | [`index-qwen-4-35B-A3B-UD-Q4_K_XL.html`](wobble-rush/index-qwen-4-35B-A3B-UD-Q4_K_XL.html) | 89 KB | up to 6 |

The Qwen version has two levels, Candy Circuit and Tumble Tower.

Each version has its own lobby names, so players of different versions never end up in the same lobby: play the same one as your friends.

The rest of this section describes the Fable 5.2 version, which was later extended with two more levels, and after that into [Wobble Rush Deluxe](#wobble-rush-deluxe).

### Fable 5.2's Wobble Rush

A party game with bean-shaped monsters with googly eyes. Race over obstacle courses before the timer runs out, then try to be the last one standing in the final.

#### Controls

| Controller | Keyboard and mouse | Action |
|---|---|---|
| Left stick | WASD / arrow keys | Move |
| Right stick | Mouse (click the game first) | Look |
| A | Space | Jump |
| X or B | Shift | Dive |
| Y | C | Camera behind you |
| Start | Esc | Pause |
| D-pad and A | Mouse | Menus |

#### The three jumps

- **Jump:** 1.65 m. A short tap gives a short hop.
- **Double jump:** press jump again within a quarter second of landing: 2.55 m.
- **Triple jump:** do it once more while running for a somersault: 4.13 m. Standing still, the third jump is refused.

Three stars at the bottom of the screen show where you are in the chain.

#### Levels

The host picks one level, or "all three, one after another".

- **Candy Dash:** about 300 m. Spinning sweeper bars, sliding rafts, turntables, a hammer bridge, trampolines, pistons, a wall you can clear with a triple jump, and a hill with boulders rolling down.
- **Sky Scramble:** shorter but much less forgiving. Stepping stones, beams with no rails, lifts, a floor that crumbles behind you, and a narrow hill with fast boulders.
- **Meltdown (the final):** five floors of hexagon tiles over a sea of goo. A tile drops out shortly after anyone touches it. Fall in and you are out; the last racer standing wins.

#### Rules

- **Races:** reach the finish before the timer runs out. Everyone who makes it qualifies, ranked by time. Falling off puts you back at the last checkpoint.
- **Final:** no respawns. Eliminated players watch the rest from a spectator camera.
- **Solo run:** race the ghost of your own best time on each course. In Meltdown your best is the longest time survived.
- In the last 30 seconds of a race the music speeds up.

#### How it works

- **One file:** [`wobble-rush/index-fable-5.2.html`](wobble-rush/index-fable-5.2.html), about 1,500 lines of JavaScript, using [three.js](https://threejs.org/) and [PeerJS](https://peerjs.com/) from a CDN.
- **Monsters** are built from simple shapes in four body types and eight colours. The pupils sit on springs and are pushed around by the body's acceleration, which is what makes the eyes googly. Waddle, squash and stretch, arm flailing and the somersault are all animated in code.
- **Physics** runs at a fixed 120 steps per second. Everything you can touch is a box, a round platform or a ball. Moving things carry you when you stand on them and launch you when they hit you.
- **Obstacles are never sent over the network.** Every obstacle's position is a pure function of the match clock, and guests synchronise their clock with the host's. So everyone sees the same sweeper in the same place.
- **Vanishing tiles** are synchronised by sending only which tile was touched and when. Every player then drops that tile at the same moment on the shared clock.
- **Players** send their own position 30 times a second through the host. Other players are drawn slightly in the past, between the last two updates, with a buffer that adapts to each connection.
- **Sound:** squeaky voices, boings and a marimba-and-whistle tune are synthesized with the Web Audio API.

### Wobble Rush Deluxe

**▶ https://stekhub.github.io/webrtc-games/wobble-rush/index-fable-5.2-deluxe.html**

Fable 5.2's version taken further: nine courses, bots, points and a champion, for up to 12 racers (bots included). The controls and the three jumps are the same as above. Deluxe has its own lobbies, so its players never meet players of the original.

- **The Show** (the default): three rounds drawn at random from the seven ordinary courses, then one of the two finals. Each round pays points by place (12, 10, 8, 7, 6, 5, 4, 3, 2, then 1), and the final counts double. In a race only finishers score. Nobody is eliminated between rounds; the highest total is the champion and wears the crown. The host can also pick any single course.
- **Bots:** the host can fill the field to 4, 6, 8 or 12 racers (default 8), or choose "Just people". A bot gives up its place when a person joins a full lobby. Solo play has bots too, next to your own ghost.
- A race ends at the time limit, or 3.5 seconds after the last person has finished. Bots do not hold it up.

| Course | Type | What happens |
|---|---|---|
| Candy Dash | Race | As above. |
| Sky Scramble | Race | As above. |
| Knock Knock | Race | Six walls of five doors. Some burst open, the rest only wobble. Which ones are real changes every round. |
| Tipsy Planks | Race | See-saw planks that tip toward the side with more racers on it. |
| Goo Getaway | Race | A 36 m climb past bumpers, pistons, boulders and cannons while the goo rises behind you. Fall in after your last checkpoint has gone under and you are out. |
| Trust Fall | Race | Two fields of tiles, each with one hidden solid path, new every round. Every other tile drops. |
| Spin Cycle | Survival | A hexagon floor with two spinning bars: jump the low one, stay under the high one. The outer rings drop away as time passes. |
| Meltdown | Final, survival | As above, now at night. |
| Star Summit | Final, race | A climb past boulders, bumpers, hammers and cannons. The first racer to jump up and grab the star wins. |

How it differs under the hood:

- **One file:** [`wobble-rush/index-fable-5.2-deluxe.html`](wobble-rush/index-fable-5.2-deluxe.html), about 2,000 lines of JavaScript.
- **Bots** are run by the host's browser and sent to the guests like any other racer.
- **Door and path layouts** are never sent. Every browser works them out from the same seed, taken from the round's start time.
- **See-saws** are the one obstacle that is not a pure function of the clock: each browser tilts them from the racer positions it sees.

---

## Instagib Duel

A 1999-style arena shooter. Everyone carries the same railgun and one hit kills. There is no health and there are no pickups, only aim and movement.

![Instagib Duel gameplay](media/demo.gif)

### Controls

| Key | Action |
|---|---|
| WASD / arrow keys | Move |
| Mouse | Aim |
| Left mouse button | Fire |
| Space / right mouse button / right Ctrl | Jump |
| Double-tap a direction | Dodge |
| Tab | Scoreboard |
| Enter | Chat |
| Esc | Menu |

### Rules

- The railgun recharges in 0.9 seconds after each shot.
- You respawn 1.8 seconds after dying, at the spawn point farthest from the player who killed you.
- The first player to reach the frag limit wins (5, 10, 15, 25 or 40; the host chooses).
- After a match the results show for 10 seconds, then everyone returns to the lobby and the next match starts on its own.
- **Practice vs bots** plays offline against four bots.

### Maps

The host picks the map in the lobby.

- **Neon Market:** a rooftop market at night, with containers, a central bridge, balconies and stalls.
- **Sky Plaza:** the roof of a skyscraper by day. Four corner decks around a raised centre platform, joined by glass floors you can look straight down through.

### Multiplayer features

- **Late joining:** players can join a match that is already running.
- **Host leaves? The game goes on.** The remaining players regroup within about two seconds and one of them becomes the new host.
- **Chat** with Enter. Messages are only ever shown as plain text, so nobody can inject code.
- **Mute** a player (only for you) and, as host, **kick** them. A kicked player's address is refused by the host for 24 hours.
- The game switches to low graphics by itself when the frame rate stays low.

### How it works

- **One file:** [`instagib-duel/index.html`](instagib-duel/index.html), about 2,300 lines of JavaScript.
- **Graphics:** level geometry is built from boxes in code. Textures are small GLSL programs rendered once on the GPU into colour, roughness and normal maps. The scene is rendered in HDR with bloom, a filmic tone curve and a colour grade.
- **Music** is a small sequencer with drums, bass, a distorted double-tracked guitar through a simulated amp, and synth leads.
- **Hit detection:** the shooter's browser decides whether a shot hit, so what you see is what you hit, even with lag. The host then checks the claim before it counts.
- **Anti-cheat:** anyone can edit the HTML file, so the host checks everything a guest sends:
  - *Movement:* teleporting, running too fast, flying, hovering and standing inside walls.
  - *Shooting:* fire rate, and whether a hit is plausible. The shot must start at the shooter, the target must have been at that spot within the last 2.5 seconds, and there must be a clear line of sight.
  - *Respawning:* respawning too early or away from a spawn point.

  A player who breaks a rule is first moved back to their last legal position; repeat offenders are kicked. The checks were tested with an automated honest player at 12 fps, with heavy jitter and with 1.8-second network freezes, without a single false flag.
- **Limitation:** the host is trusted. A cheating host cannot be detected, because there is no independent server to check them. Wobble Rush has no anti-cheat beyond a check that a finisher really is at the finish line.

---

## Moonquiver

A 2D archery brawler in a moonlit ruin. Everyone carries three arrows, one hit kills, and you have to pick your arrows back up. The arena wraps around at every edge.

### Controls

| | Keyboard | Controller |
|---|---|---|
| Move / aim | WASD or arrow keys | Stick or D-pad |
| Jump | Space or Z | A |
| Shoot (hold to aim, release to fire) | J or X | X or B |
| Dodge | K, C or Shift | Triggers or bumpers |
| Chat / menu | Enter / Esc | Start |

### Rules

- **Arrows** fly in a shallow arc, stick in walls and can be picked up by anyone. For the first moments of flight they lean slightly toward a rival who is nearly in their path. Your own arrow can kill you.
- **Dodge** in any of eight directions. An arrow you dodge through is caught and added to your quiver.
- **Stomp:** landing on another archer's head kills them, unless they are mid-dodge.
- **Chests:** two appear each round and hold either two arrows or a shield that absorbs one hit.
- **Rounds** end when one archer is left standing; then everyone respawns for the next round.
- **Frags:** every kill is a frag, and shooting yourself costs one. The first to the frag limit (5, 10, 15 or 20; the host chooses, default 10) wins the game, and the next game starts on its own.
- **Practice vs bots** plays offline against three bots.
- Add `?room=anything` to the address for a private set of lobbies.

### Movement

The movement follows the forgiveness rules Maddy Thorson described for Celeste: coyote time, buffered jumps, half gravity at the top of a held jump, corner correction for jumps and dodges, popping up onto ledges you dodge through, stored momentum from the moving platform, and wall jumps that work from two pixels away. Jumping out of a ground dodge gives a long, low hyper jump.

### How it works

- **One file:** [`moonquiver/index.html`](moonquiver/index.html), about 1,300 lines of JavaScript, using [PeerJS](https://peerjs.com/) from a CDN. No assets.
- **Pixel art in code:** stone, moss, vines, the sky and the archers are all painted by code onto a 480 x 272 canvas.
- **Lighting:** a WebGL pass lights the scene with lanterns, crystals, archers and flying arrows. Walls cast shadows, the painted pixels double as a bump map, and bright areas bloom.
- **Movement** uses whole-pixel steps, so questions like "is there room one pixel further" have exact answers.
- **Who decides what:** each browser decides whether its own archer was hit or caught an arrow, so a dodge you saw succeed did succeed. The stomper claims a stomp. The host owns arrows, ammo and the frag count.
- **Arrows** are sent once when fired and then simulated by every browser. Because of the homing, the shooter's browser sends one correction when the homing ends, so the arrow sticks in the same place for everyone.
- **Limitation:** there is little anti-cheat. The host checks ammo, fire rate, that a guest only speaks for its own archer and that a stomp is plausible, but a modified client could ignore hits.
- **Sound** and music are synthesized with the Web Audio API.

---

## Starblade

**▶ https://stekhub.github.io/webrtc-games/starblade/**

A third-person laser sword duel on a platform above a dying star, for up to 6 players. It is one HTML file, [`starblade/index.html`](starblade/index.html): the arena, the fighters and the sound are all made in code.

### Controls

| Key | Action |
|---|---|
| WASD / arrow keys | Move |
| Mouse | Look |
| Left mouse button | Attack. Hold to chain. |
| Right mouse button / Space | Jump. Hold to jump higher. |
| C / Shift | Crouch. Tap while moving to roll. |
| Q / mouse wheel / 1, 2, 3 | Change style |
| Enter | Chat |
| Esc | Menu |

### Combat

The keys you hold when you attack pick the slash: none or W is overhead, A or D is sideways, W+A or W+D is diagonal down, S+A or S+D is diagonal up.

| Style | Damage per hit | Longest chain | Notes |
|---|---|---|---|
| Fast | 15 | 7 | Bounces off a block |
| Medium | 30 | 5 | Bounces off a block |
| Strong | 60 (85 overhead) | 3 | Slow, pushes through blocks, cannot repeat the same swing |

- **Blocking** is automatic while you face the attack and are not swinging. It drains your guard. With no guard left the hit breaks through for half damage and staggers you.
- **Blade locks:** when two swings meet they may lock. Click fast to win. The loser is thrown to the ground.
- **Kick:** jump again while against an opponent to kick them down. A kick can send them off the platform.
- **Fast specials:** crouch + W + attack is a lunge. S + attack with an opponent behind you is a back stab.
- **Medium specials:** W + jump + attack is a flip slash. S + attack with an opponent behind you is a back sweep.
- **Strong special:** W + jump + attack is a leap strike. It kills in one hit and leaves you wide open.
- **Any style:** attack at the end of a roll for a roll stab, and attack over a fallen opponent to plunge the blade down.
- You can also flip off pillars by jumping again in the air next to one.

### Rules

Everyone fights everyone, with respawns. Each kill is a frag; falling off on your own costs one. The first player to the frag limit (10 by default) wins, and the next game starts on its own. Add `?room=name` to the address for a private lobby. Practice mode has 1 to 3 bots.

### How it works

Each player's machine moves its own fighter and judges what its own blade touches. The host is the referee: it checks each claim, decides whether the hit was blocked, and owns health and the score. The blade position is a pure function of the fighter's state, so every machine draws the same swing.

## Galewing

**▶ https://stekhub.github.io/webrtc-games/galewing/**

Arcade dogfights among floating islands in the eye of a storm, for up to 8 pilots. It is one HTML file, [`galewing/index.html`](galewing/index.html): the islands, the sky, the planes, the sound and the music are all made in code.

### Controls

| Key | Action |
|---|---|
| Mouse | Steer: the plane turns toward where you look |
| Left mouse button | Guns |
| Right mouse button / Space | Missile |
| W / Shift / up arrow | Boost |
| S / down arrow | Airbrake: slower, but turns tighter |
| A, D / Q, E / left and right arrows | Barrel roll |
| C | Look back |
| Tab | Scoreboard |
| Enter | Chat |
| Esc | Menu |

### Airframes

| Airframe | Hull | Guns | Missiles | Notes |
|---|---|---|---|---|
| Dart | 80 | 6 damage, 12.5 shots a second | 2 | Fastest and tightest turn |
| Talon | 100 | 8 damage, 10 shots a second | 2 | All-rounder |
| Anvil | 140 | 14 damage, 6 shots a second | 3 | Slowest |

You can change airframe in the menu, the lobby and the pause menu; during a match the change applies from your next take-off.

### Combat

- **Guns** fire where you look, as long as the nose is within a few degrees of it. Each target carries a lead marker: put the reticle on it. Guns overheat if you hold the trigger too long.
- **Missiles** do 55 damage. Hold a target near your nose for one second, within 950 m, to lock; without a lock the missile flies straight. Each missile reloads in 7 seconds.
- **Barrel roll** when a missile is close and it usually loses you. The roll has a cooldown, shown as an arc under the reticle.
- **Boost** drains a tank that refills on its own. Diving gains speed and climbing costs it.
- **Stone rings:** fly through one for a burst of speed and a full boost tank.
- **Clouds** hide you from missile locks and from other pilots' target markers.
- **Pickups** come back 20 seconds after they are taken: repair (+60 hull), overdrive (10 seconds of double damage and endless boost) and shield (absorbs 50 damage).
- **The storm:** hitting rock, sinking into the cloud sea or touching the storm wall destroys you. Outside the eye you have 6 seconds to turn back.

### Rules

- **Dogfight:** every pilot for themselves. The first to the kill limit wins (10, 15, 25 or 40; default 15).
- **Skycrown:** the crown waits in the middle of the map. Whoever carries it scores a point a second and is visible to everyone, even in cloud. Shoot the carrier down and the crown is yours. The first to the points limit wins (60, 100 or 150; default 100).
- You are back in the air 3.5 seconds after going down, with 2.5 seconds of protection. Crashing while under fire counts as the attacker's kill.
- **Skies:** Sunspire Reach (golden hour, large islands around a mountain) and Moonfall Shards (night, many small islands around a great ring). The host picks.
- **Bots:** the host can fill the sky to 4, 6 or 8 pilots (default 4). Bots leave as people join. **Practice vs bots** plays offline against five bots at one of three skill levels.
- Add `?room=name` to the address for a private set of lobbies.

### How it works

- **One file:** [`galewing/index.html`](galewing/index.html), about 2,300 lines of JavaScript, using [three.js](https://threejs.org/) and [PeerJS](https://peerjs.com/) from a CDN.
- **Islands** are generated from a seed, so every player builds the same map. The functions that shape the meshes also answer "is this point inside rock", so what you see is what you can hit.
- **Sky:** the storm wall, the cloud sea, the sky and the aurora are shaders. The clouds are sorted sprites. The scene is rendered in HDR with bloom and a colour grade.
- **Who decides what:** each browser flies its own plane and judges its own gun hits. A locked missile is judged by its target's browser, so a roll you saw work did work. The host owns hull points, kills, pickups and the crown.
- **Anti-cheat:** the host checks guests' speed, teleporting, gun hits against fire rate and range, missile count and respawn timing. Repeat offenders are kicked.
- **Limitation:** the host is trusted, and a modified client could ignore a missile aimed at it. Bots are flown by the host's browser, so they stop while the host's tab is hidden.

## Orbweaver

**▶ https://stekhub.github.io/webrtc-games/orbweaver/**

Up to 8 riders race hover-sleds around a tiny planet, and every sled leaves a wall of light behind it. Touch a wall and you are out. It is one HTML file, [`orbweaver/index.html`](orbweaver/index.html): the planets, the sky, the sleds, the sound and the music are all made in code.

### Controls

| Keyboard | Controller | Action |
|---|---|---|
| A, D / left and right arrows | Left stick or D-pad | Steer |
| W / up arrow / Shift | RT, RB or X | Boost |
| S / down arrow | LT or LB | Brake: slower, but turns tighter |
| Space | A | Jump. When you are out, Space or a click rides along with a survivor |
| E, F, Q or left Ctrl | B or Y | Use item |
| Tab | | Standings |
| Enter | | Chat |
| Esc | Start | Menu. Your sled keeps going while it is open |

On a touch screen, hold the left or right side to steer, tap the lower middle to jump and the upper middle to use an item, and hold two fingers to boost.

### Riding

- **Walls** are solid up to 3.2 m. The glow above that is only light.
- **Jump** peaks at about 5 m, enough to clear a wall if you take off 6 to 20 m before it at normal speed. It recharges in 2.4 seconds. While you are in the air you leave no wall, so every jump leaves a gap.
- **Boost** adds 42% speed and empties the tank in about 3 seconds. The tank refills slowly on its own and quickly while you ride within 3.4 m of any wall.
- **Launch pads** throw you about 17 m up.
- **Crystal spires** are solid. You cannot jump them.
- **The globe** in the corner shows the side of the planet you are on, with your heading at the top.

### Pickups

| Pickup | What it does |
|---|---|
| Surge | Full tank and 3.5 seconds at 1.6 times normal speed |
| Shield | Survives one crash and breaks the wall you hit |
| Breaker | Press E: every wall within 24 m of you is gone |
| Phase | Press E: 2.6 seconds of riding through walls. You leave no wall meanwhile |

### Rules

- **Last Rider:** rounds. Walls stay until the round ends. Each time someone crashes, every rider still riding scores a point. After 45 seconds all sleds speed up, a little more each second. The first to the goal with a clear lead wins.
- **Frenzy:** you are back 2.5 seconds after a crash, with 1.6 seconds of protection. Your wall is 300 m long and grows 45 m with each point, up to 760 m; it dissolves when you crash. A rider who hits your wall gives you a point. Hitting your own wall or a spire costs one.
- **Goal:** 10, 15, 20, 30 or 50 points; the host chooses, default 20.
- **Planets:** Thalassa (an ocean moon), Cinder (small and volcanic) and Glacia (wide and frozen). The host picks.
- **Bots:** the host can fill the planet to 4, 6 or 8 riders (default 4). Bots leave as people join. **Practice vs bots** plays offline against 1, 3, 5 or 7 bots at one of three skill levels.
- Add `?room=name` to the address for a private set of lobbies.

### How it works

- **One file:** [`orbweaver/index.html`](orbweaver/index.html), about 1,700 lines of JavaScript, using [three.js](https://threejs.org/) and [PeerJS](https://peerjs.com/) from a CDN.
- **Planets:** each surface is a small GLSL program, painted once into cube maps. Spires and launch pads are placed from a seed, so every player gets the same planet.
- **Walls:** a sled drops a trail point every 1.5 m and sends it through the host, so every browser builds the same walls from the same points.
- **Who decides what:** each browser moves its own sled and judges its own crashes against the walls it sees. The host owns the score, the pickups and the rounds.
- **Other riders** move at a known speed, so they are drawn where they should be now, not where they were when their last update was sent. In a test with two browsers on one machine, positions agreed to within about 1.5 m.
- **Anti-cheat:** the host counts a crash for any guest who rides through a wall that has stood for 0.7 seconds, and checks speed, jumps across the planet, pickup range, item use and respawn timing.
- **Hidden tabs:** physics is also driven by a worker timer, so a host's bots keep riding while the host's tab is hidden. Your own sled keeps riding too, straight ahead.
- **Limitation:** the host is trusted.

## Slicepunk

**▶ https://stekhub.github.io/webrtc-games/slicepunk/**

Up to 6 players run, jump and wall-kick around a cluster of floating islands and fight with energy blades. The blade is not a button: it follows the right stick, so a flick is a slash and a circle is a spin. Every fighter is built from about 4,000 small cubes, and a blade removes exactly the cubes it passes through. Whatever is no longer attached falls off. It is one HTML file, [`slicepunk/index.html`](slicepunk/index.html).

### Controls

| Controller | Keyboard and mouse | Action |
|---|---|---|
| Left stick | W A S D / arrow keys | Run |
| **Right stick** | **Mouse** (left click centres it) | **The blade.** It swings around your fighter: centre points it straight ahead of them, up is up, left and right are their left and right |
| RT or A | Space / right mouse button | Jump (hold for height) |
| LT or B | Shift or C | Crouch; in the air: stomp |
| LB / RB | Q / E | Turn the camera |
| Back | Tab | Scoreboard |
| | Enter | Chat |
| Start | Esc | Menu. The match goes on while it is open |

With a controller, press A or RT on the "Click to play" screen and you never need the mouse.

Nothing aims for you. Your fighter faces the way you steer and the camera only trails behind, so getting a rival in front of your blade is your job. The blade is 1.7 m long, longer than a fighter is tall, and kills out to about 2 m.

### Moves

- **Double and triple jump:** jump again right as you land. The third jump needs a run-up and goes about 4 m high.
- **Long jump:** crouch and jump while running. About 6.5 m.
- **Backflip:** crouch and jump while standing. About 3.5 m high.
- **Side flip:** turn around sharply and jump.
- **Wall kick:** jump while touching a wall in the air. Two walls close together can be climbed.
- **Stomp:** crouch in the air. Players standing close to where you land are thrown into the air.
- **Mushrooms** bounce you about 6 m up. Gold platforms move.

### Cutting

- Crossed blades do nothing but spark and hiss. There is no blocking.
- A blade that touches a body cuts it where it touches, one cube (3.5 cm) wide. A cut that does not go all the way through is only a scar.
- What a cut separates comes away in one piece, in the pose it had: half a forearm with its hand, an upper arm with the whole forearm, the hips with both legs.
- A killed fighter is not blown apart. The body drops as it was cut: headless, or in the two halves the blade made.
- **One arm off:** your blade follows the stick much more slowly. If it was the sword arm, the other hand takes the sword.
- **One leg off:** no running, only short hops that go a little astray.
- You die only when **both arms** or **both legs** are gone, when you are **sliced in half** or when you are **beheaded**. Losing the top of your head does not count; losing more than half of it does.
- Falling off the islands also kills you. Nobody scores for it.

### Rules

- First to the kill goal wins: 5, 10, 15 or 20; the host chooses, default 10.
- You are back 2.2 seconds after dying, whole again, with 1.6 seconds of protection.
- **Practice vs bots** plays offline against 1 to 5 bots (Options). Bots follow the same rules: they face where they run, so they charge, swing on the way past and come back.
- Late joining, host hand-over, chat, mute and kick work as in Instagib Duel. Add `?room=name` to the address for a private set of lobbies.

### How it works

- **One file:** [`slicepunk/index.html`](slicepunk/index.html), about 1,800 lines of JavaScript, using [three.js](https://threejs.org/) and [PeerJS](https://peerjs.com/) from a CDN.
- **Bodies:** ten rigid parts (torso, head, two-part arms and legs), each a grid of 3.5 cm cubes drawn as one instanced mesh. The insides glow, so a cut shows.
- **Cuts:** each frame the blade's path since the last frame is traced through the grids of every nearby body part. The cubes it crosses are removed. Then the game works out what still hangs together, inside each part and across the joints. Everything not connected to the chest becomes one rigid body that tumbles and lands on its own cubes.
- **Who decides what:** each browser moves its own fighter. The attacker's browser works out which cubes a blade removed and sends that list to the host. The host checks it, applies it, decides deaths and passes it on, so every browser removes the same cubes. In a test with two browsers the cube counts of a damaged body matched exactly, also for a player who joined later.
- **Anti-cheat:** the host accepts a cut only from an attacker within 7 m of the victim, not during spawn protection, and only so many cubes per second. A refused cut is undone in the attacker's browser. Movement is checked only for teleporting.
- **Limitation:** the host is trusted.

---

## How the networking works (all games)

- **Peer-to-peer over WebRTC.** PeerJS's free public server only introduces the players to each other. After that, all game data goes directly between browsers.
- **Matchmaking without a server.** The lobby names are fixed (`…-0`, `…-1`, …). Pressing Play tries to *claim* lobby 0 on the PeerJS server. If that works, you are the host; if the name is taken, you join whoever holds it. A full lobby, or one that does not answer within 10 seconds, sends you on to the next number.
- **Ping** depends on who is hosting. It is fine within one continent and playable but noticeable across the Atlantic.

## Running it locally

Serve the folder with any static web server, for example:

```
python -m http.server 8000
```

Then open http://localhost:8000 for the Wobble Rush versions, http://localhost:8000/instagib-duel/ for Instagib Duel, http://localhost:8000/moonquiver/ for Moonquiver, http://localhost:8000/starblade/ for Starblade, http://localhost:8000/galewing/ for Galewing, http://localhost:8000/orbweaver/ for Orbweaver or http://localhost:8000/slicepunk/ for Slicepunk. Opening the files directly from disk may not work, because browsers restrict modules loaded from `file://` pages.

## Support

If you like the games, please ⭐ star the repo and check out my other projects at [github.com/stekhub](https://github.com/stekhub/).

## License

[MIT](LICENSE)
