<script lang="ts" module>
  export const DESIRED_TILE_WIDTH = 120;
</script>

<script lang="ts">
  import type { TileModel } from "$lib/api/types/tiles";

  import DigitalClock from "$lib/components/DigitalClock.svelte";

  import EmptyTile from "./EmptyTile.svelte";
  import FilledTile from "./FilledTile.svelte";

  const LEFT_CLOCK_COLUMNS = 5;

  type Props = {
    tiles: TileModel[];
    rows: number;
    columns: number;
    onClickTile: (tile: TileModel) => void;
  };

  const { tiles, rows, columns, onClickTile }: Props = $props();

  let containerWidth = $state(0);
  let containerHeight = $state(0);

  const gap = 10;

  const reservedLeftColumns = $derived(
    columns > LEFT_CLOCK_COLUMNS ? LEFT_CLOCK_COLUMNS : 0,
  );

  const { tileSize, left, width, height, leftPanelWidth } = $derived.by(() => {
    const tileSize = Math.min(
      (containerWidth - gap * (columns - 1)) / columns,
      (containerHeight - gap * (rows - 1)) / rows,
    );

    const spannedWidth = tileSize * columns + gap * (columns - 1);
    const spannedHeight = tileSize * rows + gap * (rows - 1);

    const left = (containerWidth - spannedWidth) / 2;
    const leftPanelWidth =
      reservedLeftColumns > 0
        ? tileSize * reservedLeftColumns + gap * (reservedLeftColumns - 1)
        : 0;

    return {
      tileSize,
      width: spannedWidth,
      height: spannedHeight,
      left,
      leftPanelWidth,
    };
  });

  const items = $derived(
    createGridItems(tiles, rows, columns, reservedLeftColumns),
  );

  function createGridItems(
    tiles: TileModel[],
    rows: number,
    columns: number,
    reservedLeftColumns: number,
  ) {
    const out = [];
    for (let i = 0; i < rows * columns; i += 1) {
      const row = Math.floor(i / columns);
      const column = i % columns;
      if (column < reservedLeftColumns) continue;

      const tile = getTile(tiles, row, column);
      const id = tile?.id ?? `${i}`;

      out.push({ id, tile, row, column });
    }
    return out;
  }

  function getTile(tiles: TileModel[], row: number, column: number) {
    return tiles.find(
      (tile) => tile.position.row === row && tile.position.column === column,
    );
  }
</script>

<div
  class="container"
  bind:clientWidth={containerWidth}
  bind:clientHeight={containerHeight}
>
  <div
    class="grid"
    style="transform: translateX({left}px); width: {width}px; height: {height}px;"
  >
    {#if reservedLeftColumns > 0 && tileSize > 0}
      <div
        class="clock-panel"
        style="width: {leftPanelWidth}px; height: {height}px;"
      >
        <DigitalClock />
      </div>
    {/if}

    {#each items as item (item.id)}
      {@const tile = item.tile}
      {#if tile !== undefined}
        <FilledTile {tile} {tileSize} {gap} onClick={() => onClickTile(tile)} />
      {:else}
        <EmptyTile row={item.row} column={item.column} {tileSize} {gap} />
      {/if}
    {/each}
  </div>
</div>

<style>
  .grid {
    position: relative;
  }

  .clock-panel {
    position: absolute;
    top: 0;
    left: 0;
    z-index: 1;
  }

  .container {
    width: 100%;
    height: 100%;
  }
</style>
