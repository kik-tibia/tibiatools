<script lang="ts">
  import AdvancedStatsSection from "@components/build-panel/AdvancedStatsSection.svelte";
  import BasicStatsSection from "@components/build-panel/BasicStatsSection.svelte";
  import PerksSection from "@components/build-panel/PerksSection.svelte";
  import RotationSection from "@components/build-panel/RotationSection.svelte";
  import TargetsSection from "@components/build-panel/TargetsSection.svelte";
  import WeaponSection from "@components/build-panel/WeaponSection.svelte";
  import type { Build, CollapsedSections } from "@lib/damage-calc/build-state";

  let {
    buildA = $bindable(),
    buildB = $bindable(),
    perkOrder = $bindable(),
    rotationOrder = $bindable(),
    targetOrder = $bindable(),
    showSecondBuild = false,
    collapsed = $bindable(),
  }: {
    buildA: Build;
    buildB: Build;
    perkOrder: number[];
    rotationOrder: number[];
    targetOrder: number[];
    showSecondBuild?: boolean;
    collapsed: CollapsedSections;
  } = $props();
</script>

<div class="panels">
  <div class="panel-group">
    <BasicStatsSection bind:buildA bind:buildB {showSecondBuild} bind:collapsed={collapsed.basicStats} />
    <WeaponSection bind:buildA bind:buildB {showSecondBuild} bind:collapsed={collapsed.weapon} />
    <AdvancedStatsSection bind:buildA bind:buildB {showSecondBuild} bind:collapsed={collapsed.advancedStats} />
  </div>

  <div class="panel-group">
    <PerksSection bind:buildA bind:buildB {showSecondBuild} bind:collapsed={collapsed.perks} bind:perkOrder />
    <RotationSection bind:buildA bind:buildB {showSecondBuild} bind:collapsed={collapsed.rotation} bind:rotationOrder />
    <TargetsSection bind:buildA bind:buildB {showSecondBuild} bind:collapsed={collapsed.targets} bind:targetOrder />
  </div>
</div>

<style>
  @import "../../styles/breakpoints.css";

  .panels {
    display: flex;
    flex-wrap: wrap;
    gap: 1rem;
    align-items: start;
  }

  .panel-group {
    display: flex;
    flex-direction: column;
    gap: 1rem;
  }

  @media (--narrow) {
    .panels {
      flex-direction: column;
      flex-wrap: nowrap;
      align-items: stretch;
    }
  }
</style>
