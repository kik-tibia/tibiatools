<script lang="ts">
  import BuildBadge from "@components/BuildBadge.svelte";
  import "@styles/build-table.css";
  import type { Snippet } from "svelte";

  let {
    title = "",
    tableClass = "",
    showSecondBuild = false,
    collapsed = $bindable(),
    children,
  }: {
    title?: string;
    tableClass?: string;
    showSecondBuild?: boolean;
    collapsed: boolean;
    children: Snippet;
  } = $props();

  const COLLAPSED_ICON = "▶︎";
  const EXPANDED_ICON = "▼︎";
</script>

<table class="build-table {tableClass}">
  <colgroup>
    <col class="col-labels" />
    {#if !collapsed}
      <col class="col-build" />
      {#if showSecondBuild}
        <col class="col-build" />
      {/if}
    {/if}
  </colgroup>
  <thead>
    <tr>
      <th class="toggle-cell">
        <button class="section-toggle" onclick={() => (collapsed = !collapsed)} aria-expanded={!collapsed}>
          <span class="toggle-icon">{collapsed ? COLLAPSED_ICON : EXPANDED_ICON}</span>
          {title}
        </button>
      </th>
      {#if !collapsed}
        <th>
          {#if showSecondBuild}
            <BuildBadge build="a">Build A</BuildBadge>
          {/if}
        </th>
        {#if showSecondBuild}
          <th>
            <BuildBadge build="b">Build B</BuildBadge>
          </th>
        {/if}
      {/if}
    </tr>
  </thead>
  {#if !collapsed}
    <tbody>{@render children()}</tbody>
  {/if}
</table>
