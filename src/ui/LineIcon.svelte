<script lang="ts">
  interface Props {
    paths: readonly string[];
  }

  let { paths }: Props = $props();
</script>

<svg class="line-icon" viewBox="0 0 24 24" aria-hidden="true">
  {#each paths as d (d)}
    <path {d} />
  {/each}
</svg>

<style>
  .line-icon {
    flex: none;
    width: 16px;
    height: 16px;
    fill: none;
    stroke: currentColor;
    stroke-width: 2;
    stroke-linecap: round;
    stroke-linejoin: round;
  }
</style>
