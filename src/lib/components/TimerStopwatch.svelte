<script lang="ts">
  import { onDestroy } from "svelte";
  import { impactFeedback } from "@tauri-apps/plugin-haptics";

  type Mode = "stopwatch" | "timer";

  let mode = $state<Mode>("stopwatch");

  // Stopwatch state
  let swRunning = $state(false);
  let swElapsedMs = $state(0);
  let swStartedAt = 0;
  let swInterval: ReturnType<typeof setInterval> | null = null;

  // Timer state
  const PRESETS_SECONDS = [60, 300, 600, 900, 1800];
  let timerDurationMs = $state(300_000); // default 5 min
  let timerRemainingMs = $state(300_000);
  let timerRunning = $state(false);
  let timerFinished = $state(false);
  let timerEndsAt = 0;
  let timerInterval: ReturnType<typeof setInterval> | null = null;

  function triggerHaptic() {
    try {
      impactFeedback("light");
    } catch {
      // Haptics unavailable outside mobile/Tauri runtime
    }
  }

  function playBeep() {
    try {
      const AudioCtx =
        window.AudioContext ||
        (window as unknown as { webkitAudioContext: typeof AudioContext })
          .webkitAudioContext;
      if (!AudioCtx) return;
      const ctx = new AudioCtx();
      const now = ctx.currentTime;

      for (let i = 0; i < 3; i += 1) {
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = "sine";
        osc.frequency.setValueAtTime(880, now + i * 0.22);
        gain.gain.setValueAtTime(0.18, now + i * 0.22);
        gain.gain.exponentialRampToValueAtTime(0.001, now + i * 0.22 + 0.18);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start(now + i * 0.22);
        osc.stop(now + i * 0.22 + 0.19);
      }
    } catch {
      // Audio playback blocked or unavailable
    }
  }

  function clearSwInterval() {
    if (swInterval !== null) {
      clearInterval(swInterval);
      swInterval = null;
    }
  }

  function clearTimerInterval() {
    if (timerInterval !== null) {
      clearInterval(timerInterval);
      timerInterval = null;
    }
  }

  function toggleStopwatch() {
    triggerHaptic();
    if (swRunning) {
      swElapsedMs = Date.now() - swStartedAt;
      swRunning = false;
      clearSwInterval();
    } else {
      swStartedAt = Date.now() - swElapsedMs;
      swRunning = true;
      swInterval = setInterval(() => {
        swElapsedMs = Date.now() - swStartedAt;
      }, 40);
    }
  }

  function resetStopwatch() {
    triggerHaptic();
    swRunning = false;
    swElapsedMs = 0;
    clearSwInterval();
  }

  function toggleTimer() {
    triggerHaptic();
    if (timerFinished) {
      resetTimer();
      return;
    }
    if (timerRunning) {
      timerRemainingMs = Math.max(0, timerEndsAt - Date.now());
      timerRunning = false;
      clearTimerInterval();
    } else {
      if (timerRemainingMs <= 0) {
        timerRemainingMs = timerDurationMs;
      }
      timerEndsAt = Date.now() + timerRemainingMs;
      timerRunning = true;
      timerFinished = false;
      timerInterval = setInterval(() => {
        const remaining = timerEndsAt - Date.now();
        if (remaining <= 0) {
          timerRemainingMs = 0;
          timerRunning = false;
          timerFinished = true;
          clearTimerInterval();
          triggerHaptic();
          playBeep();
        } else {
          timerRemainingMs = remaining;
        }
      }, 100);
    }
  }

  function resetTimer() {
    triggerHaptic();
    timerRunning = false;
    timerFinished = false;
    timerRemainingMs = timerDurationMs;
    clearTimerInterval();
  }

  function selectPreset(seconds: number) {
    triggerHaptic();
    clearTimerInterval();
    timerRunning = false;
    timerFinished = false;
    timerDurationMs = seconds * 1000;
    timerRemainingMs = seconds * 1000;
  }

  function adjustTimer(deltaSeconds: number) {
    if (timerRunning) return;
    triggerHaptic();
    timerFinished = false;
    const nextMs = Math.max(10_000, timerRemainingMs + deltaSeconds * 1000);
    timerDurationMs = nextMs;
    timerRemainingMs = nextMs;
  }

  function switchMode(nextMode: Mode) {
    if (mode === nextMode) return;
    triggerHaptic();
    mode = nextMode;
  }

  function formatStopwatch(ms: number) {
    const totalCentis = Math.floor(ms / 10);
    const centis = String(totalCentis % 100).padStart(2, "0");
    const totalSeconds = Math.floor(totalCentis / 100);
    const seconds = String(totalSeconds % 60).padStart(2, "0");
    const totalMinutes = Math.floor(totalSeconds / 60);
    const minutes = String(totalMinutes % 60).padStart(2, "0");
    const hours = Math.floor(totalMinutes / 60);

    if (hours > 0) {
      return `${String(hours).padStart(2, "0")}:${minutes}:${seconds}.${centis}`;
    }
    return `${minutes}:${seconds}.${centis}`;
  }

  function formatTimer(ms: number) {
    const totalSeconds = Math.ceil(ms / 1000);
    const seconds = String(totalSeconds % 60).padStart(2, "0");
    const totalMinutes = Math.floor(totalSeconds / 60);
    const minutes = String(totalMinutes % 60).padStart(2, "0");
    const hours = Math.floor(totalMinutes / 60);

    if (hours > 0) {
      return `${String(hours).padStart(2, "0")}:${minutes}:${seconds}`;
    }
    return `${minutes}:${seconds}`;
  }

  const timerProgress = $derived(
    timerDurationMs > 0
      ? Math.max(0, Math.min(100, (timerRemainingMs / timerDurationMs) * 100))
      : 0,
  );

  onDestroy(() => {
    clearSwInterval();
    clearTimerInterval();
  });
</script>

<div class="ts-container">
  <div class="mode-tabs" role="tablist" aria-label="Timer or Stopwatch">
    <button
      type="button"
      role="tab"
      aria-selected={mode === "stopwatch"}
      class="mode-tab"
      class:active={mode === "stopwatch"}
      onclick={() => switchMode("stopwatch")}
    >
      Stopwatch
    </button>
    <button
      type="button"
      role="tab"
      aria-selected={mode === "timer"}
      class="mode-tab"
      class:active={mode === "timer"}
      onclick={() => switchMode("timer")}
    >
      Timer
    </button>
  </div>

  {#if mode === "stopwatch"}
    <div class="panel-body">
      <div class="readout">{formatStopwatch(swElapsedMs)}</div>

      <div class="controls">
        <button
          type="button"
          class="ctrl-btn primary"
          class:running={swRunning}
          onclick={toggleStopwatch}
        >
          {swRunning ? "Pause" : swElapsedMs > 0 ? "Resume" : "Start"}
        </button>
        <button
          type="button"
          class="ctrl-btn secondary"
          disabled={swElapsedMs === 0 && !swRunning}
          onclick={resetStopwatch}
        >
          Reset
        </button>
      </div>
    </div>
  {:else}
    <div class="panel-body">
      <div class="timer-display-row">
        <button
          type="button"
          class="nudge-btn"
          disabled={timerRunning}
          onclick={() => adjustTimer(-60)}
          aria-label="Subtract 1 minute"
        >
          -1m
        </button>
        <div class="readout" class:finished={timerFinished}>
          {formatTimer(timerRemainingMs)}
        </div>
        <button
          type="button"
          class="nudge-btn"
          disabled={timerRunning}
          onclick={() => adjustTimer(60)}
          aria-label="Add 1 minute"
        >
          +1m
        </button>
      </div>

      <div class="progress-track">
        <div
          class="progress-fill"
          class:finished={timerFinished}
          style="width: {timerProgress}%"
        ></div>
      </div>

      <div class="presets">
        {#each PRESETS_SECONDS as sec (sec)}
          <button
            type="button"
            class="preset-chip"
            class:selected={!timerRunning &&
              !timerFinished &&
              timerDurationMs === sec * 1000 &&
              timerRemainingMs === sec * 1000}
            onclick={() => selectPreset(sec)}
          >
            {sec / 60}m
          </button>
        {/each}
      </div>

      <div class="controls">
        <button
          type="button"
          class="ctrl-btn primary"
          class:running={timerRunning}
          class:finished={timerFinished}
          onclick={toggleTimer}
        >
          {#if timerFinished}
            Done
          {:else if timerRunning}
            Pause
          {:else if timerRemainingMs < timerDurationMs && timerRemainingMs > 0}
            Resume
          {:else}
            Start
          {/if}
        </button>
        <button
          type="button"
          class="ctrl-btn secondary"
          disabled={!timerRunning &&
            !timerFinished &&
            timerRemainingMs === timerDurationMs}
          onclick={resetTimer}
        >
          Reset
        </button>
      </div>
    </div>
  {/if}
</div>

<style>
  .ts-container {
    display: flex;
    flex-direction: column;
    width: 100%;
    background: rgba(255, 255, 255, 0.04);
    border: 1px solid rgba(255, 255, 255, 0.08);
    border-radius: 14px;
    padding: 0.75rem;
    gap: 0.65rem;
    user-select: none;
  }

  .mode-tabs {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 0.35rem;
    background: rgba(0, 0, 0, 0.28);
    padding: 0.25rem;
    border-radius: 10px;
  }

  .mode-tab {
    border: none;
    background: transparent;
    color: rgba(255, 255, 255, 0.6);
    font-size: clamp(0.75rem, 1.5vw, 0.9rem);
    font-weight: 600;
    padding: 0.4rem 0.5rem;
    border-radius: 8px;
    cursor: pointer;
    transition:
      background-color 0.15s ease,
      color 0.15s ease;
  }

  .mode-tab.active {
    background: rgba(96, 165, 250, 0.2);
    color: #93c5fd;
  }

  .panel-body {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.6rem;
  }

  .timer-display-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    width: 100%;
    gap: 0.35rem;
  }

  .readout {
    font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas,
      monospace;
    font-variant-numeric: tabular-nums;
    font-size: clamp(1.5rem, 3.6vw, 2.5rem);
    font-weight: 700;
    letter-spacing: 0.04em;
    color: #ffffff;
    line-height: 1.1;
    text-align: center;
    flex: 1;
  }

  .readout.finished {
    color: #f87171;
    animation: pulse-alert 0.9s ease-in-out infinite;
  }

  .nudge-btn {
    border: 1px solid rgba(255, 255, 255, 0.1);
    background: rgba(255, 255, 255, 0.06);
    color: rgba(255, 255, 255, 0.85);
    border-radius: 8px;
    padding: 0.35rem 0.5rem;
    font-size: 0.75rem;
    font-weight: 600;
    cursor: pointer;
    transition:
      background-color 0.15s ease,
      opacity 0.15s ease;
  }

  .nudge-btn:disabled {
    opacity: 0.35;
    cursor: default;
  }

  .nudge-btn:not(:disabled):active {
    background: rgba(255, 255, 255, 0.14);
  }

  .progress-track {
    width: 100%;
    height: 4px;
    border-radius: 999px;
    background: rgba(255, 255, 255, 0.08);
    overflow: hidden;
  }

  .progress-fill {
    height: 100%;
    background: #60a5fa;
    border-radius: 999px;
    transition: width 0.12s linear;
  }

  .progress-fill.finished {
    background: #f87171;
  }

  .presets {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 0.35rem;
    width: 100%;
  }

  .preset-chip {
    border: 1px solid rgba(255, 255, 255, 0.1);
    background: rgba(255, 255, 255, 0.05);
    color: rgba(255, 255, 255, 0.75);
    border-radius: 999px;
    padding: 0.22rem 0.55rem;
    font-size: 0.75rem;
    font-weight: 600;
    cursor: pointer;
    transition:
      background-color 0.15s ease,
      border-color 0.15s ease,
      color 0.15s ease;
  }

  .preset-chip.selected {
    background: rgba(96, 165, 250, 0.2);
    border-color: rgba(96, 165, 250, 0.55);
    color: #93c5fd;
  }

  .controls {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 0.5rem;
    width: 100%;
  }

  .ctrl-btn {
    border: none;
    border-radius: 10px;
    padding: 0.55rem 0.75rem;
    font-size: clamp(0.8rem, 1.5vw, 0.95rem);
    font-weight: 600;
    cursor: pointer;
    transition:
      transform 0.08s ease,
      opacity 0.15s ease,
      background-color 0.15s ease;
  }

  .ctrl-btn:active:not(:disabled) {
    transform: scale(0.97);
  }

  .ctrl-btn:disabled {
    opacity: 0.35;
    cursor: default;
  }

  .ctrl-btn.primary {
    background: #3b82f6;
    color: #ffffff;
  }

  .ctrl-btn.primary.running {
    background: #f59e0b;
    color: #111827;
  }

  .ctrl-btn.primary.finished {
    background: #ef4444;
    color: #ffffff;
  }

  .ctrl-btn.secondary {
    background: rgba(255, 255, 255, 0.09);
    color: rgba(255, 255, 255, 0.85);
    border: 1px solid rgba(255, 255, 255, 0.1);
  }

  @keyframes pulse-alert {
    0%,
    100% {
      opacity: 1;
    }
    50% {
      opacity: 0.45;
    }
  }
</style>
