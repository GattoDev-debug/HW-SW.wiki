<html>
<body>
<!--StartFragment--><html><head></head><body><h1>APU</h1>
<p>The APU handles audio. It generates sound in real time by synthesizing waveforms sample by sample and feeding them into Godot's <code>AudioStreamGenerator</code>. The design is loosely based on the NES APU — two pulse channels, a triangle channel, and a noise channel.</p>
<p>Sample rate is <strong>44,100 Hz</strong>. Buffer length is <strong>50ms</strong>.</p>
<hr>
<h2>Channels</h2>
<h3>Pulse 1 &amp; Pulse 2</h3>
<p>Square/pulse waves. The core of the sound. A duty cycle controls what fraction of each cycle is "on" vs "off" — when it's on the wave outputs <code>+1.0</code>, when it's off it outputs <code>-1.0</code>.</p>
<pre><code>duty 0.5  → classic square wave, full and buzzy
duty 0.25 → thinner, more NES-sounding
duty 0.125 → very thin, almost clicking
</code></pre>
<p>Each channel has its own frequency, volume, and duty cycle. Pulse 1 starts enabled by default; Pulse 2 starts disabled.</p>
<h3>Triangle</h3>
<p>A smoother wave than pulse — no harsh edges, sounds rounder. Good for bass lines or melody that needs to sit back in the mix. The math is just an absolute value applied to a sawtooth, which makes the output linearly ramp up and then back down.</p>
<p>Starts disabled by default.</p>
<h3>Noise</h3>
<p>Pure white noise — a completely random sample every frame. Useful for percussion, explosions, static, anything percussive or textural. Very simple internally: just <code>randf_range(-1.0, 1.0)</code>.</p>
<p>Starts disabled by default.</p>
<hr>
<h2>Mixing</h2>
<p>Each frame the APU:</p>
<ol>
<li>Asks Godot how many audio samples it needs</li>
<li>For each sample, sums the output of every enabled channel, each scaled by its volume</li>
<li>Clamps the result to <code>[-1.0, 1.0]</code> so it doesn't clip</li>
<li>Pushes it out as a stereo frame — same signal on both sides</li>
<li>Advances the internal time clock by <code>1.0 / 44100</code></li>
</ol>
<hr>
<h2>Enabling channels</h2>
<p>Set these directly on the APU object:</p>
<pre><code class="language-gdscript">apu.pulse1_enabled = true
apu.pulse2_enabled = true
apu.triangle_enabled = true
apu.noise_enabled = false
</code></pre>
<hr>
<h2>Setting properties directly</h2>
<p>You can just set properties on the APU directly:</p>
<pre><code class="language-gdscript">apu.pulse1_freq = 440.0
apu.pulse1_volume = 0.2
apu.pulse1_duty = 0.5

apu.pulse2_freq = 220.0
apu.triangle_freq = 110.0
</code></pre>
<hr>
<h2>The register interface</h2>
<p>The APU also has a fake hardware register system if you want to feel like you're writing for real hardware:</p>
<pre><code class="language-gdscript">apu.write_register("PULSE1_FREQ", 440.0)
apu.write_register("PULSE1_VOL", 0.15)
apu.read_register("PULSE1_FREQ")  # → 440.0
</code></pre>
<p>It does the same thing as setting properties directly — it's just an alternate interface. <code>write_register</code> updates both the register map and the actual property.</p>
<p><strong>Available registers:</strong></p>

Register | What it controls
-- | --
PULSE1_FREQ | Pulse 1 frequency in Hz
PULSE1_VOL | Pulse 1 volume (0.0–1.0)
PULSE1_DUTY | Pulse 1 duty cycle (0.0–1.0)
PULSE2_FREQ | Pulse 2 frequency in Hz
PULSE2_VOL | Pulse 2 volume (0.0–1.0)
PULSE2_DUTY | Pulse 2 duty cycle (0.0–1.0)
TRI_FREQ | Triangle frequency in Hz
TRI_VOL | Triangle volume (0.0–1.0)
NOISE_VOL | Noise volume (0.0–1.0)


<p>Note: <code>noise_enabled</code> isn't in the register map — toggle that directly on the APU.</p></body></html><!--EndFragment-->
</body>
</html>