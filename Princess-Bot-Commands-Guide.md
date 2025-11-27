<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Princess Bot Commands Guide</h1>
<p>The Princess Bot Commands system allows players to issue real-time orders to bot-controlled forces during gameplay. Whether you need Princess to focus fire on a priority target, retreat to a specific edge, or coordinate artillery strikes, these commands give you tactical control without pausing the game.</p>
<p>Commands can be issued two ways:</p>
<ul>
<li><strong>GUI Panel</strong> - Click-based interface with visual menus (recommended for most players)</li>
<li><strong>Chat Commands</strong> - Text-based commands for advanced users and scripting</li>
</ul>
<p>This guide covers both methods.</p>
<hr>
<h2>Quick Reference</h2>

Button | Function | Notes
-- | -- | --
Pause/Continue | Toggle bot actions on/off | Only available when no human units remain
Maneuver | Apply tactical presets | 12 presets available
Set Behavior | Switch to saved profile | Uses saved behavior configurations
Retreat | Order retreat direction | 6 options including "Nearest Edge"
Priority Target | Focus fire on unit | Select enemy first, then choose which bot
Ignore Target | Avoid targeting unit | Select enemy first, then choose which bot
Request Victory | End the game | Contextual - appears when needed


<p>Using the wrong separator is a common source of errors. Double-check your format based on how you're entering the command.</p>
<ul>
<li>Single hex: <code>0815</code></li>
<li>Multiple hexes (chat): <code>0815-0816-0817</code></li>
<li>Multiple hexes (GUI): <code>0815, 0816, 0817</code></li>
</ul>
<hr>
<h2>Tactical Examples</h2>
<h3>Example 1: Coordinated Assault (GUI)</h3>
<p><strong>Scenario:</strong> You have two bot lances. You want Lance A to charge while Lance B provides covering fire.</p>
<p><strong>Method:</strong></p>
<ol>
<li>Click <strong>Maneuver</strong> → <strong>Alpha Strike</strong> → <strong>Lance_A_Bot</strong></li>
<li>Click <strong>Maneuver</strong> → <strong>Stay At Range</strong> → <strong>Lance_B_Bot</strong></li>
</ol>
<p><strong>Result:</strong> Lance A charges aggressively while Lance B hangs back and engages at distance.</p>
<hr>
<h3>Example 2: Smoke Screen Cover (Chat)</h3>
<p><strong>Scenario:</strong> Your units need to cross open ground under enemy observation.</p>
<p><strong>Method:</strong></p>
<pre><code>Princess: ar : VOLLEY SMOKE 0815-0816-0817-0818
</code></pre>
<p><strong>Result:</strong> Simultaneous smoke deployment creates instant concealment corridor.</p>
<hr>
<h3>Example 3: Area Denial (Chat)</h3>
<p><strong>Scenario:</strong> Enemy units are trying to flee toward board edge.</p>
<p><strong>Method:</strong></p>
<pre><code>Princess: ar : BARRAGE MINE 1201-1202-1203-1301-1302-1303
</code></pre>
<p><strong>Result:</strong> Sustained bombardment blocks retreat path; mines create lasting hazard.</p>
<hr>
<h3>Example 4: Night Illumination (Chat)</h3>
<p><strong>Scenario:</strong> Night battle - you need to reveal enemy positions.</p>
<p><strong>Method:</strong></p>
<pre><code>Princess: ar : BARRAGE FLARE 0920-0921-1020-1021
</code></pre>
<p><strong>Result:</strong> Continuous illumination reveals hidden units, improves targeting.</p>
<hr>
<h3>Example 5: Emergency Stop (Chat)</h3>
<p><strong>Scenario:</strong> Friendly unit unexpectedly enters ongoing barrage zone.</p>
<p><strong>Method:</strong></p>
<pre><code>Princess: ar : HALT
</code></pre>
<p><strong>Result:</strong> All artillery immediately ceases fire.</p>
<hr>
<h3>Example 6: Focus Fire (GUI)</h3>
<p><strong>Scenario:</strong> Enemy assault 'Mech is tearing through your lines. You need all bots to focus it down.</p>
<p><strong>Method:</strong></p>
<ol>
<li>Click <strong>Priority Target</strong> → <strong>[ID:5 Atlas AS7-D]</strong> → <strong>Bot_Alpha</strong></li>
<li>Click <strong>Priority Target</strong> → <strong>[ID:5 Atlas AS7-D]</strong> → <strong>Bot_Bravo</strong></li>
<li>Click <strong>Maneuver</strong> → <strong>Alpha Strike</strong> → <strong>Bot_Alpha</strong></li>
<li>Click <strong>Maneuver</strong> → <strong>Alpha Strike</strong> → <strong>Bot_Bravo</strong></li>
</ol>
<p><strong>Result:</strong> Both bots prioritize the Atlas and engage aggressively.</p>
<hr>
<h2>Troubleshooting</h2>
<p><strong>Q: Buttons are grayed out</strong></p>
<ul>
<li>Ensure you're not in lobby/setup phase - commands only work during active gameplay</li>
<li>Verify you have allied bots or are designated as Game Master</li>
</ul>
<p><strong>Q: My priority target command seems to be ignored</strong></p>
<ul>
<li>Princess may override priority if the target is unreachable or other threats are more immediate</li>
<li>Priority is a preference, not an absolute order - Princess still uses tactical judgment</li>
</ul>
<p><strong>Q: No artillery units fire after command</strong></p>
<ul>
<li>Check if the bot actually has off-board artillery units assigned</li>
<li>Verify artillery units haven't been destroyed</li>
<li>Confirm the bot is under your command (allied bot or GM control)</li>
</ul>
<p><strong>Q: Chat command doesn't work</strong></p>
<ul>
<li>Verify exact syntax: <code>BotName: command : arguments</code></li>
<li>Check bot name spelling - bot names are case-sensitive</li>
<li>Commands (both abbreviations and full names) are case-insensitive</li>
<li>Artillery ORDER and AMMO codes are conventionally uppercase but will work either way</li>
<li>Target hexes must be dash-separated in chat (0815-0816, not 0815, 0816)</li>
</ul>
<p><strong>Q: I gave conflicting commands (Priority + Ignore on same unit)</strong></p>
<ul>
<li>The most recent command takes precedence</li>
<li>To fix, use Clear Ignored (<code>cl</code>) or issue a new priority command</li>
</ul>
<p><strong>Q: Do commands persist after save/load?</strong></p>
<ul>
<li>Bot behavior settings are saved with the game</li>
<li>Manual targeting commands (priority/ignore) persist through save/load</li>
</ul>
<hr>
<h2>Tips and Best Practices</h2>
<p><strong>General Tips:</strong></p>
<ul>
<li>Commands take effect immediately - no confirmation needed</li>
<li>Multiple commands can be combined (e.g., set Tight Formation + retreat North)</li>
<li>Each command requires selecting which bot receives the order</li>
<li>Use <code>Princess: sh</code> to view current bot settings if you're unsure what's active</li>
</ul>
<p><strong>Artillery Tips:</strong></p>
<ul>
<li>Always issue Cease Fire (<code>HALT</code>) before repositioning friendly units near barrage zones</li>
<li>Use Free Fire (<code>AUTO</code>) after manual artillery missions to restore AI control</li>
<li>Smoke and flare barrages are more useful than many players realize</li>
</ul>
<p><strong>Multi-Bot Tips:</strong></p>
<ul>
<li>Give different bots different roles using Maneuvers (one aggressive, one defensive)</li>
<li>Use Priority Target on multiple bots to focus fire on dangerous enemies</li>
<li>Consider using Disperse if enemy artillery is hitting your clustered forces</li>
</ul>
<p><strong>Troubleshooting Tips:</strong></p>
<ul>
<li>When in doubt, use <code>Princess: li</code> to list all available commands</li>
<li>If Princess isn't behaving as expected, use <code>Princess: sh</code> to check current settings</li>
<li>The bot will acknowledge commands in chat - watch for confirmation messages</li>
</ul></body></html><!--EndFragment-->
</body>
</html>