# WebRTC Games

Multiplayer browser games. Each one is a single HTML file with no assets and no game server: graphics, sound and music are generated in code, and players connect to each other directly over WebRTC.

| Game | Play | What it is |
|---|---|---|
| **Wobble Rush** | **▶ https://stekhub.github.io/webrtc-games/** | Wobbly obstacle races with googly-eyed monsters, in five versions: one by each Claude model and one by Qwen. Best with a controller. |
| **Instagib Duel** | **▶ https://stekhub.github.io/webrtc-games/instagib-duel/** | A fast one-hit-kill arena shooter for up to 6 players. Mouse and keyboard. |
| **Moonquiver** | **▶ https://stekhub.github.io/webrtc-games/moonquiver/** | A 2D archery brawler for up to 6 players. Three arrows, one hit kills. Keyboard or controller. |
| **Starblade** | **▶ https://stekhub.github.io/webrtc-games/starblade/** | A third-person laser sword duel for up to 6 players. Three styles, directional slashes, blocks and blade locks. Mouse and keyboard. |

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

The rest of this section describes the Fable 5.2 version, which was later extended with two more levels.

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

## How the networking works (all games)

- **Peer-to-peer over WebRTC.** PeerJS's free public server only introduces the players to each other. After that, all game data goes directly between browsers.
- **Matchmaking without a server.** The lobby names are fixed (`…-0`, `…-1`, …). Pressing Play tries to *claim* lobby 0 on the PeerJS server. If that works, you are the host; if the name is taken, you join whoever holds it. A full lobby, or one that does not answer within 10 seconds, sends you on to the next number.
- **Ping** depends on who is hosting. It is fine within one continent and playable but noticeable across the Atlantic.

## Running it locally

Serve the folder with any static web server, for example:

```
python -m http.server 8000
```

Then open http://localhost:8000 for the Wobble Rush versions http://localhost:8000/instagib-duel/ for Instagib Duel http://localhost:8000/moonquiver/ for Moonquiver or http://localhost:8000/starblade/ for Starblade. Opening the files directly from disk may not work, because browsers restrict modules loaded from `file://` pages.

## Support

If you like the games, please ⭐ star the repo and check out my other projects at [github.com/stekhub](https://github.com/stekhub/).

## License

[MIT](LICENSE)
