<script lang="ts">
  import BuildBadge from "@components/BuildBadge.svelte";
  import Tooltip from "@components/Tooltip.svelte";

  let {
    showSecondBuild,
    effectiveDptA,
    effectiveDptB,
    effectiveDphA,
    effectiveDphB,
    damageFromCharmsA,
    damageFromCharmsB,
    isDptAHigher,
    isDptBHigher,
    isDphAHigher,
    isDphBHigher,
    isDamageFromCharmsAHigher,
    isDamageFromCharmsBHigher,
    pctIncreaseA,
    pctIncreaseB,
    showIncrease,
  }: {
    showSecondBuild: boolean;
    effectiveDptA: number;
    effectiveDptB: number;
    effectiveDphA: number;
    effectiveDphB: number;
    damageFromCharmsA: number;
    damageFromCharmsB: number;
    isDptAHigher: boolean;
    isDptBHigher: boolean;
    isDphAHigher: boolean;
    isDphBHigher: boolean;
    isDamageFromCharmsAHigher: boolean;
    isDamageFromCharmsBHigher: boolean;
    pctIncreaseA: number;
    pctIncreaseB: number;
    showIncrease: boolean;
  } = $props();
</script>

{#snippet values(aVal: number, aHigh: boolean, bVal: number, bHigh: boolean, withPct: boolean)}
  <td class={["num", { highlight: showSecondBuild && aHigh }]}>
    {#if showSecondBuild}
      <span class="build-tag">
        <BuildBadge build="a">Build A</BuildBadge>
        {#if withPct && showIncrease}
          <span class={["pct-diff", { positive: pctIncreaseA > 0, negative: pctIncreaseA < 0 }]}>
            {pctIncreaseA > 0 ? "+" : ""}{pctIncreaseA.toFixed(2)}%
          </span>
        {/if}
      </span>
    {/if}
    <span>{aVal.toFixed(1)}</span>
  </td>
  {#if showSecondBuild}
    <td class={["num", { highlight: showSecondBuild && bHigh }]}>
      <span class="build-tag">
        <BuildBadge build="b">Build B</BuildBadge>
        {#if withPct && showIncrease}
          <span class={["pct-diff", { positive: pctIncreaseB > 0, negative: pctIncreaseB < 0 }]}>
            {pctIncreaseB > 0 ? "+" : ""}{pctIncreaseB.toFixed(2)}%
          </span>
        {/if}
      </span>
      <span>{bVal.toFixed(1)}</span>
    </td>
  {/if}
{/snippet}

<table class="summary build-table data-table fixed-width-table stacked-table">
  <colgroup>
    <col class="col-labels" />
    <col class="col-build" />
    {#if showSecondBuild}
      <col class="col-build" />
    {/if}
  </colgroup>
  {#if showSecondBuild}
    <thead>
      <tr>
        <th>Summary</th>
        <th>
          <div class="build-head">
            <BuildBadge build="a">Build A</BuildBadge>
            {#if showIncrease}
              <span class={["pct-diff", { positive: pctIncreaseA > 0, negative: pctIncreaseA < 0 }]}>
                {pctIncreaseA > 0 ? "+" : ""}{pctIncreaseA.toFixed(2)}%
              </span>
            {/if}
          </div>
        </th>
        <th>
          <div class="build-head">
            <BuildBadge build="b">Build B</BuildBadge>
            {#if showIncrease}
              <span class={["pct-diff", { positive: pctIncreaseB > 0, negative: pctIncreaseB < 0 }]}>
                {pctIncreaseB > 0 ? "+" : ""}{pctIncreaseB.toFixed(2)}%
              </span>
            {/if}
          </div>
        </th>
      </tr>
    </thead>
  {/if}
  <tbody>
    <tr>
      <td>
        <Tooltip
          label={"Effective damage per turn"}
          tip={"The average damage you would deal per turn, using the defined rotation, taking into account resistances, mitigation, crits and fatals. Includes all charms."} />
      </td>
      {@render values(effectiveDptA, isDptAHigher, effectiveDptB, isDptBHigher, true)}
    </tr>
    <tr>
      <td>
        <Tooltip
          label={"Effective damage per hit"}
          tip={"The average damage you would deal per hit, using the defined rotation, taking into account resistances, mitigation, crits and fatals. Includes crit charms but not elemental charms."} />
      </td>
      {@render values(effectiveDphA, isDphAHigher, effectiveDphB, isDphBHigher, false)}
    </tr>
    <tr>
      <td>
        <Tooltip label={"Damage from charms"} tip={"Average damage from charms per turn."} />
      </td>
      {@render values(
        damageFromCharmsA,
        isDamageFromCharmsAHigher,
        damageFromCharmsB,
        isDamageFromCharmsBHigher,
        false,
      )}
    </tr>
  </tbody>
</table>

<style>
  @import "../styles/breakpoints.css";

  .summary th {
    padding: var(--header-cell-padding);
  }

  .summary td {
    border: 1px solid var(--border-color);
  }

  .build-head {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 0.35rem;
  }

  .num {
    font-weight: 600;
  }

  .build-tag {
    display: none;
  }

  .num.highlight {
    background: var(--highlight-bg);
  }

  .pct-diff {
    display: inline-block;
    font-size: 0.8rem;
    font-weight: 600;
    padding: 0.15rem 0.4rem;
    background: var(--input-bg);
    border-radius: 0.25rem;
  }

  .pct-diff.positive {
    color: var(--positive-color);
  }

  .pct-diff.negative {
    color: var(--negative-color);
  }

  @media (--narrow) {
    .summary {
      width: 100%;
      max-width: calc(var(--label-col-width) + var(--build-col-width));
    }

    .summary colgroup {
      display: none;
    }

    .summary td {
      border: none;
      border-bottom: 1px solid var(--border-color);
    }

    .summary td.num::before {
      content: none;
    }

    .summary .build-tag {
      display: flex;
      align-items: center;
      gap: 0.35rem;
    }
  }
</style>
