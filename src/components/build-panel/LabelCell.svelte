<script lang="ts">
  import type { Snippet } from "svelte";
  import BuildBadge from "@components/BuildBadge.svelte";

  let {
    build,
    showSecondBuild,
    children,
  }: {
    build: "a" | "b";
    showSecondBuild: boolean;
    children?: Snippet;
  } = $props();
</script>

<td class={{ "stacked-only": build === "b" }}>
  <div class="label">
    <span>{@render children?.()}</span>
    {#if showSecondBuild}
      <span class="stacked-only"><BuildBadge {build}>{build.toUpperCase()}</BuildBadge></span>
    {/if}
  </div>
</td>

<style>
  .label {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 0.35rem;
    overflow-wrap: anywhere;
  }
</style>
