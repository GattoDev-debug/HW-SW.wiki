<html>
<body>
<!--StartFragment--><html><head></head><body><h1>HW-SW</h1>
<p>A fake retro hardware stack running inside Godot Engine. It has a CPU, a PPU (graphics), APU (audio), and RAM (memory) — all written in GDScript — and you program it by writing ROM scripts that talk to the hardware to make things happen on screen and through speakers.</p>
<hr>
<h2>How to run it</h2>
<ol>
<li>Get <strong>Godot 4.6.3-stable</strong></li>
<li>Open the project</li>
<li>Press F5</li>
</ol>
<p><strong>Controls while running:</strong></p>

Key | What it does
-- | --
Enter | Pause / unpause the CPU
Page Down | Trigger a crash (demo ROM only)


<hr>
<h2>How it fits together</h2>
<pre><code>CPU
├── PPU  (graphics)
├── APU  (audio)
├── RAM  (memory)
└── ROM  (your program)
</code></pre>
<p>The CPU creates the PPU, APU, RAM, loads the ROM, injects references to everything into it, and calls <code>rom.tick(delta)</code> every frame. That's the whole system.</p>
<hr>
<h2>Pages</h2>
<ul>
<li>[[CPU]] — lifecycle, halt, panic</li>
<li>[[PPU]] — framebuffer, drawing functions, font</li>
<li>[[APU]] — channels, waveforms, register interface</li>
<li>[[RAM]] — memory</li>
<li>[[Writing a ROM]] — how to write programs for this thing</li>
</ul></body></html><!--EndFragment-->
</body>
</html>