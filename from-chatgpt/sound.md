let audioCtx, engine;
function audio() {
  audioCtx ||= new (window.AudioContext || window.webkitAudioContext)();
  if (audioCtx.state === "suspended") audioCtx.resume();
  return audioCtx;
}
function startEngine() {
  const c = audio();
  if (engine) return;
  const filter = c.createBiquadFilter(), gain = c.createGain();
  filter.type = "lowpass"; filter.frequency.value = 850;
  gain.gain.value = 0.025;
  const low = c.createOscillator(), high = c.createOscillator();
  low.type = "sawtooth"; high.type = "square";
  low.frequency.value = 38; high.frequency.value = 76;
  low.connect(filter); high.connect(filter); filter.connect(gain).connect(c.destination);
  low.start(); high.start();
  engine = { low, high, gain };
}
function updateEngine(speedKmh) {
  startEngine();
  const c = audio(), s = Math.max(0, Math.min(180, Number(speedKmh) || 0));
  engine.low.frequency.setTargetAtTime(38 + s * 1.8, c.currentTime, 0.08);
  engine.high.frequency.setTargetAtTime(76 + s * 3.6, c.currentTime, 0.08);
  engine.gain.gain.setTargetAtTime(0.018 + s * 0.00018, c.currentTime, 0.1);
}
function stopEngine() {
  if (!engine) return;
  const c = audio(), e = engine; engine = null;
  e.gain.gain.setTargetAtTime(0, c.currentTime, 0.04);
  e.low.stop(c.currentTime + 0.2); e.high.stop(c.currentTime + 0.2);
}
function playHorn() {
  const c = audio(), gain = c.createGain();
  gain.gain.setValueAtTime(0.0001, c.currentTime);
  gain.gain.exponentialRampToValueAtTime(0.18, c.currentTime + 0.025);
  gain.gain.setValueAtTime(0.18, c.currentTime + 0.28);
  gain.gain.exponentialRampToValueAtTime(0.0001, c.currentTime + 0.38);
  [410, 510].forEach((hz) => {
    const osc = c.createOscillator(); osc.type = "square"; osc.frequency.value = hz;
    osc.connect(gain); osc.start(); osc.stop(c.currentTime + 0.4);
  });
  gain.connect(c.destination);
}