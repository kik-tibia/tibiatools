<script lang="ts">
  import { onMount, untrack } from "svelte";
  import BuildPanel from "@components/build-panel/BuildPanel.svelte";
  import BuildBadge from "@components/BuildBadge.svelte";
  import ResultsSummary from "@components/ResultsSummary.svelte";
  import SpellBreakdown from "@components/SpellBreakdown.svelte";
  import type { SpellRawEffective } from "@data/spells";
  import { computeDamageFromCharms, computeDamagePerHit, computeDamagePerTurn, computeResults } from "@lib/damage-calc";
  import {
    buildTabTitle,
    defaultCollapsed,
    type Build,
    type CalculatorState,
    type CollapsedSections,
  } from "@lib/damage-calc/build-state";
  import {
    resolveCreatures,
    resolvePerks,
    resolveSpellDamages,
    resolveSpells,
    resolveStances,
    resolveWeapon,
  } from "@lib/damage-calc/build-state-resolver";
  import { packState, unpackState } from "@lib/damage-calc/url-pack";

  let { initial }: { initial: CalculatorState } = $props();

  // Seed from the live URL, not just `initial`: replaceState keeps it current, so
  // in-progress edits survive HMR re-init. On a fresh load this equals `initial`.
  const seed: CalculatorState = untrack(() =>
    typeof window !== "undefined"
      ? (unpackState(new URLSearchParams(window.location.search).get("s")) ?? initial)
      : initial,
  );

  let A: Build = $state(seed.A);
  let B: Build = $state(seed.B);
  let perkOrder: number[] = $state(seed.perkOrder ?? []);
  let rotationOrder: number[] = $state(seed.rotationOrder ?? []);
  let targetOrder: number[] = $state(seed.targetOrder ?? []);
  let showSecondBuild: boolean = $state(!!seed.showSecondBuild);
  let collapsed: CollapsedSections = $state(seed.collapsed ?? defaultCollapsed());
  let buildName: string = $state(seed.buildName ?? "");

  function currentState(): CalculatorState {
    return { version: 2, A, B, perkOrder, rotationOrder, targetOrder, showSecondBuild, collapsed, buildName };
  }

  let stancesA = $derived(resolveStances(A.stats.stanceIds));
  let stancesB = $derived(resolveStances(B.stats.stanceIds));
  let weaponChoiceA = $derived(resolveWeapon(A.weapon));
  let weaponChoiceB = $derived(resolveWeapon(B.weapon));
  let perkChoicesA = $derived(resolvePerks(A.perks));
  let perkChoicesB = $derived(resolvePerks(B.perks));
  let spellChoicesA = $derived(resolveSpells(A.rotation));
  let spellChoicesB = $derived(resolveSpells(B.rotation));
  let targetChoicesA = $derived(resolveCreatures(A.targets));
  let targetChoicesB = $derived(resolveCreatures(B.targets));
  let resultsA = $derived(
    computeResults(A.stats, stancesA, weaponChoiceA, perkChoicesA, spellChoicesA, targetChoicesA),
  );
  let resultsB = $derived(
    computeResults(B.stats, stancesB, weaponChoiceB, perkChoicesB, spellChoicesB, targetChoicesB),
  );
  let spellDamageChoicesA = $derived(resolveSpellDamages(A.rotation, resultsA));
  let spellDamageChoicesB = $derived(resolveSpellDamages(B.rotation, resultsB));
  let effectiveDptA = $derived(computeDamagePerTurn(spellDamageChoicesA));
  let effectiveDptB = $derived(computeDamagePerTurn(spellDamageChoicesB));
  let effectiveDphA = $derived(computeDamagePerHit(spellDamageChoicesA));
  let effectiveDphB = $derived(computeDamagePerHit(spellDamageChoicesB));
  let damageFromCharmsA = $derived(computeDamageFromCharms(spellDamageChoicesA));
  let damageFromCharmsB = $derived(computeDamageFromCharms(spellDamageChoicesB));

  const toMap = (arr: SpellRawEffective[]) => new Map(arr.map((x) => [x.id, x]));
  let mapA = $derived(toMap(resultsA));
  let mapB = $derived(toMap(resultsB));
  const isAHigher = (id: number) =>
    Number(mapA.get(id)?.effective.avg ?? 0) >= Number(mapB.get(id)?.effective.avg ?? 0);
  const isBHigher = (id: number) =>
    Number(mapB.get(id)?.effective.avg ?? 0) >= Number(mapA.get(id)?.effective.avg ?? 0);
  const epsilon = 1e-9;
  let isDptAHigher = $derived(effectiveDptA >= effectiveDptB - epsilon);
  let isDptBHigher = $derived(effectiveDptB >= effectiveDptA - epsilon);
  let isDphAHigher = $derived(effectiveDphA >= effectiveDphB - epsilon);
  let isDphBHigher = $derived(effectiveDphB >= effectiveDphA - epsilon);
  let isDamageFromCharmsAHigher = $derived(damageFromCharmsA >= damageFromCharmsB - epsilon);
  let isDamageFromCharmsBHigher = $derived(damageFromCharmsB >= damageFromCharmsA - epsilon);
  let pctIncreaseA = $derived((effectiveDptA / effectiveDptB - 1) * 100);
  let pctIncreaseB = $derived((effectiveDptB / effectiveDptA - 1) * 100);
  let showIncrease = $derived(Number.isFinite(pctIncreaseA) && Number.isFinite(pctIncreaseB));

  function writePackedToUrl() {
    const q = new URLSearchParams(window.location.search);
    q.set("s", packState(currentState()));

    const qs = q.toString();
    const url = qs
      ? `${window.location.pathname}?${qs}${window.location.hash}`
      : `${window.location.pathname}${window.location.hash}`;
    window.history.replaceState(null, "", url);
  }

  let didHydrate = false;
  let t: number | undefined;

  function scheduleWrite() {
    if (!didHydrate) return;
    if (t) window.clearTimeout(t);
    t = window.setTimeout(writePackedToUrl, 150);
  }

  onMount(() => {
    didHydrate = true;
    const onPop = () => {
      const s = new URLSearchParams(window.location.search).get("s");
      const st = unpackState(s);
      if (!st) return;
      A = st.A;
      B = st.B;
      perkOrder = st.perkOrder ?? [];
      rotationOrder = st.rotationOrder ?? [];
      targetOrder = st.targetOrder ?? [];
      showSecondBuild = !!st.showSecondBuild;
      collapsed = st.collapsed ?? defaultCollapsed();
      buildName = st.buildName ?? "";
    };
    window.addEventListener("popstate", onPop);
    return () => window.removeEventListener("popstate", onPop);
  });

  $effect(() => {
    A;
    B;
    perkOrder;
    rotationOrder;
    targetOrder;
    showSecondBuild;
    buildName;
    collapsed.basicStats;
    collapsed.advancedStats;
    collapsed.weapon;
    collapsed.perks;
    collapsed.rotation;
    collapsed.targets;
    scheduleWrite();
  });

  $effect(() => {
    document.title = buildTabTitle(buildName);
  });

  let copied = $state(false);
  async function copyLink() {
    await navigator.clipboard.writeText(window.location.href);
    copied = true;
    setTimeout(() => (copied = false), 1200);
  }

  function copyBuildAtoB() {
    B = $state.snapshot(A);
  }
  function copyBuildBtoA() {
    A = $state.snapshot(B);
  }
</script>

<section class="top-bar">
  <div class="summary-wrapper">
    <ResultsSummary
      {showSecondBuild}
      {effectiveDptA}
      {effectiveDptB}
      {effectiveDphA}
      {effectiveDphB}
      {damageFromCharmsA}
      {damageFromCharmsB}
      {isDptAHigher}
      {isDptBHigher}
      {isDphAHigher}
      {isDphBHigher}
      {isDamageFromCharmsAHigher}
      {isDamageFromCharmsBHigher}
      {pctIncreaseA}
      {pctIncreaseB}
      {showIncrease} />
  </div>

  <div class="build-toolbar">
    <div class="build-toolbar-row">
      <label class="build-name">
        Build name:
        <input type="text" bind:value={buildName} />
      </label>
    </div>
    <div class="build-toolbar-row">
      {#if showSecondBuild}
        <div class="toolbar-group">
          <button type="button" onclick={copyBuildBtoA}>Copy entire build from B to A</button>
          <button type="button" onclick={copyBuildAtoB}>Copy entire build from A to B</button>
        </div>
      {/if}
      <div class="toolbar-group">
        <button type="button" onclick={copyLink}>{copied ? "Copied!" : "Share"}</button>
        <button
          type="button"
          class={["compare-btn", { active: showSecondBuild }]}
          onclick={() => {
            showSecondBuild = !showSecondBuild;
            scheduleWrite();
          }}>
          {showSecondBuild ? "Hide comparison" : "Compare builds"}
        </button>
      </div>
    </div>
    <div class="build-toolbar-row">
      <span>
        Please read the <a href="/tools/calculator/guide">guide</a>. Last updated
        <b>2026-12-26</b> (<a href="/tools/calculator/changelog">changelog</a>).
      </span>
    </div>
  </div>
</section>

<section class="main-grid">
  <div class="panel">
    <BuildPanel
      bind:buildA={A}
      bind:buildB={B}
      bind:perkOrder
      bind:rotationOrder
      bind:targetOrder
      {showSecondBuild}
      bind:collapsed />
  </div>

  <div class="panel breakdown-panel">
    <div>
      {#if showSecondBuild}
        <h3 class="breakdown-title"><BuildBadge build="a">Build A</BuildBadge></h3>
      {/if}
      <SpellBreakdown
        results={resultsA}
        vocation={A.stats.vocation}
        rotation={A.rotation}
        showHighlighting={showSecondBuild}
        isHigher={isAHigher} />
    </div>

    {#if showSecondBuild}
      <div>
        <h3 class="breakdown-title"><BuildBadge build="b">Build B</BuildBadge></h3>
        <SpellBreakdown
          results={resultsB}
          vocation={B.stats.vocation}
          rotation={B.rotation}
          showHighlighting={true}
          isHigher={isBHigher} />
      </div>
    {/if}
  </div>
</section>

<style>
  @import "../styles/breakpoints.css";

  .top-bar {
    display: flex;
    flex-wrap: wrap-reverse;
    gap: 1rem;
    justify-content: space-between;
    margin-bottom: 1rem;
  }

  .build-toolbar {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
    margin-left: auto;
    min-width: 0;
  }

  .build-toolbar-row {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    align-items: center;
    justify-content: flex-end;
  }

  .toolbar-group {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    justify-content: flex-end;
  }

  .build-toolbar button {
    padding: 0.5rem 0.75rem;
    border: 1px solid var(--input-border);
    border-radius: 0.5rem;
    background: transparent;
    cursor: pointer;
    color: inherit;
  }

  .build-toolbar button:hover {
    background: var(--btn-hover-bg);
  }

  .main-grid {
    display: flex;
    flex-wrap: wrap;
    gap: 1rem;
  }

  .compare-btn.active {
    background: var(--btn-active-bg);
    border-color: var(--btn-active-border);
  }

  .build-name {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    min-width: 0;
    white-space: nowrap;
  }

  .build-name input {
    padding: 0.25rem 0.4rem;
    font: inherit;
    border: 1px solid var(--input-border);
    border-radius: 0.25rem;
    background: var(--input-bg);
    width: 25rem;
    min-width: 0;
    color: inherit;
  }

  .build-name input:focus {
    outline: none;
    box-shadow: var(--focus-ring);
    border-color: var(--focus-border);
  }

  .panel {
    min-width: 0;
    padding-bottom: 1rem;
  }

  .breakdown-panel {
    display: flex;
    flex-wrap: wrap;
    gap: 2rem;
  }

  .breakdown-title {
    margin: 0 0 0.5rem 0;
  }

  @media (--narrow) {
    .main-grid {
      display: flex;
      flex-direction: column;
      flex-wrap: nowrap;
      gap: 1.5rem;
    }

    .summary-wrapper {
      width: 100%;
    }
  }
</style>
