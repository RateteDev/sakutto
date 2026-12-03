<script lang="ts">
  interface Props {
    paths: readonly string[];
    size?: number;
  }

  let { paths, size = 16 }: Props = $props();
</script>

<svg class="line-icon" viewBox="0 0 24 24" width={size} height={size} aria-hidden="true">
  {#each paths as d (d)}
    <path {d} />
  {/each}
</svg>

<style>
  .line-icon {
    flex: none;
    fill: none;
    stroke: currentColor;
    stroke-width: 2;
    stroke-linecap: round;
    stroke-linejoin: round;
  }
</style>
