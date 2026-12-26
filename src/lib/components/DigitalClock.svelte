<script lang="ts">
  import { onMount } from "svelte";

  import TimerStopwatch from "./TimerStopwatch.svelte";

  let hoursMinutes = $state("");
  let secondsString = $state("");
  let ampmString = $state("");
  let weekdayString = $state("");
  let dateString = $state("");

  function updateClock() {
    const now = new Date();

    let hours = now.getHours();
    const minutes = String(now.getMinutes()).padStart(2, "0");
    const seconds = String(now.getSeconds()).padStart(2, "0");
    const ampm = hours >= 12 ? "PM" : "AM";

    hours = hours % 12;
    hours = hours ? hours : 12;
    const hoursStr = String(hours).padStart(2, "0");

    hoursMinutes = `${hoursStr}:${minutes}`;
    secondsString = seconds;
    ampmString = ampm;

    weekdayString = now.toLocaleDateString(undefined, { weekday: "long" });
    dateString = now.toLocaleDateString(undefined, {
      month: "short",
      day: "numeric",
      year: "numeric",
    });
  }

  onMount(() => {
    updateClock();
    const interval = setInterval(updateClock, 1000);
    return () => clearInterval(interval);
  });
</script>

<aside class="clock-sidebar">
  <div class="big-clock-section">
    <div class="time-wrapper">
      <span class="time-main">{hoursMinutes}</span>
      <div class="time-meta">
        <span class="ampm">{ampmString}</span>
        <span class="seconds">{secondsString}</span>
      </div>
    </div>

    <div class="date-wrapper">
      <span class="weekday">{weekdayString}</span>
      <span class="date">{dateString}</span>
    </div>
  </div>

  <div class="bottom-widget">
    <TimerStopwatch />
  </div>
</aside>

<style>
  .clock-sidebar {
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    width: 100%;
    height: 100%;
    padding: clamp(0.6rem, 1.5vw, 1.25rem);
    background: rgba(255, 255, 255, 0.03);
    border: 1px solid rgba(255, 255, 255, 0.08);
    backdrop-filter: blur(10px);
    border-radius: 16px;
    box-shadow: 0 8px 28px rgba(0, 0, 0, 0.3);
    overflow: hidden;
    user-select: none;
    gap: 0.75rem;
  }

  .big-clock-section {
    flex: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    min-height: 0;
    gap: 0.5rem;
  }

  .time-wrapper {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 0.5rem;
  }

  .time-main {
    font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas,
      monospace;
    font-variant-numeric: tabular-nums;
    font-size: clamp(2.8rem, 7vw, 5.5rem);
    font-weight: 800;
    letter-spacing: 0.04em;
    color: #ffffff;
    text-shadow: 0 0 24px rgba(96, 165, 250, 0.25);
    line-height: 1;
  }

  .time-meta {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: flex-start;
    gap: 0.2rem;
  }

  .ampm {
    font-size: clamp(0.85rem, 1.6vw, 1.2rem);
    font-weight: 700;
    color: #60a5fa;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    line-height: 1;
  }

  .seconds {
    font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas,
      monospace;
    font-variant-numeric: tabular-nums;
    font-size: clamp(1.1rem, 2.2vw, 1.75rem);
    font-weight: 600;
    color: rgba(255, 255, 255, 0.65);
    line-height: 1;
  }

  .date-wrapper {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.15rem;
    text-align: center;
  }

  .weekday {
    font-size: clamp(0.95rem, 1.8vw, 1.3rem);
    font-weight: 600;
    color: rgba(255, 255, 255, 0.9);
    letter-spacing: 0.03em;
  }

  .date {
    font-size: clamp(0.8rem, 1.4vw, 1.05rem);
    font-weight: 500;
    color: rgba(255, 255, 255, 0.55);
    letter-spacing: 0.04em;
  }

  .bottom-widget {
    flex-shrink: 0;
    width: 100%;
  }
</style>
