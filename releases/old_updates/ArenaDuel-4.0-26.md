<h3>ArenaDuel 4.0 — rebuilt for smoothness</h3>
<p>This is a complete performance rebuild of the game engine. Every mode, map, weapon, bot, and feature from 3.4 is still here — progress, skins, trophies and settings carry over automatically.</p>
<ul>
<li><b>Much smoother gameplay:</b> the game loop no longer fights the menus for the main thread, settings are cached instead of re-read dozens of times a second, and gunfire/footstep sounds reuse pooled audio players instead of allocating new ones mid-fight.</li>
<li><b>Smarter netcode:</b> position updates now run at 30 Hz through the existing interpolation buffer — same smooth movement, a lot less Wi-Fi and battery load in big matches.</li>
<li><b>Effects are cheaper:</b> tracers, impacts, casings and bullet holes share geometry instead of creating new GPU meshes on every shot.</li>
<li><b>Graphics respond instantly:</b> quality, anti-aliasing and the FPS cap now apply mid-match, render scale drops automatically on Fast, and auto-quality reacts in 2 seconds instead of 5. Menus no longer render at full frame rate behind the overlays.</li>
<li><b>Same online play:</b> the network format is unchanged, so 4.0 players can still matchmake with friends on older versions while they update.</li>
</ul>
<p>Thanks for playing — if a match feels off, turn on the stats overlay (Settings) and send a screenshot of the FPS/buffer numbers.</p>
