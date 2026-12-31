<script lang="ts">
  import ClipboardPasteInput from "@components/build-panel/ClipboardPasteInput.svelte";
  import LabelCell from "@components/build-panel/LabelCell.svelte";
  import type { SectionTag } from "@lib/damage-calc/section-clipboard";

  let {
    sectionTag,
    showSecondBuild,
    collapsed,
    copyAtoB,
    copyBtoA,
    onCopyA,
    onCopyB,
    onPaste,
    pasteTarget = $bindable(null),
  }: {
    sectionTag: SectionTag;
    showSecondBuild: boolean;
    collapsed: boolean;
    copyAtoB: () => void;
    copyBtoA: () => void;
    onCopyA: () => string;
    onCopyB: () => string;
    onPaste: (data: unknown) => void;
    pasteTarget: "a" | "b" | null;
  } = $props();

  let copiedA = $state(false);
  let copiedB = $state(false);

  async function handleCopyA() {
    try {
      await navigator.clipboard.writeText(onCopyA());
      copiedA = true;
      setTimeout(() => (copiedA = false), 1500);
    } catch {}
  }

  async function handleCopyB() {
    try {
      await navigator.clipboard.writeText(onCopyB());
      copiedB = true;
      setTimeout(() => (copiedB = false), 1500);
    } catch {}
  }

  let expanded = $state(false);
  // force it open if paste target is non-null (e.g. if opened in non-stacked layout)
  let copyRowOpen = $derived(expanded || pasteTarget != null);

  function toggleCopyRow() {
    expanded = !copyRowOpen;
    if (!expanded) pasteTarget = null;
  }
</script>

{#if showSecondBuild}
  <tr class="section-header stacked-only">
    <td></td>
    <td>
      <div class="section-buttons">
        <button
          class={["copy-btn icon-btn", { active: copyRowOpen }]}
          onclick={toggleCopyRow}
          aria-expanded={copyRowOpen}
          title="Copy and paste">
          <img src="/copy.svg" alt="" width="14" height="14" />
          <img src="/paste.svg" alt="" width="14" height="14" />
        </button>
      </div>
    </td>
  </tr>
{/if}
<tr class={["section-header", { "copy-row": showSecondBuild, "unstacked-only": showSecondBuild && !copyRowOpen }]}>
  <LabelCell build="a" {showSecondBuild} />
  <td>
    {#if !collapsed}
      <div class="group-cell">
        <div class="section-buttons">
          {#if showSecondBuild}
            <button class="copy-btn" onclick={copyBtoA}>Copy from B</button>
          {/if}
          <button class="copy-btn icon-btn" onclick={handleCopyA} title={copiedA ? "Copied!" : "Copy to clipboard"}>
            <img src={copiedA ? "/check.svg" : "/copy.svg"} alt="" width="14" height="14" />
          </button>
          <button
            class={["copy-btn icon-btn", { active: pasteTarget === "a" }]}
            onclick={() => (pasteTarget = pasteTarget === "a" ? null : "a")}
            title="Paste from clipboard">
            <img src="/paste.svg" alt="" width="14" height="14" />
          </button>
        </div>
        {#if pasteTarget === "a"}
          <ClipboardPasteInput build="a" {sectionTag} {onPaste} />
        {/if}
      </div>
    {/if}
  </td>
  {#if showSecondBuild}
    <LabelCell build="b" {showSecondBuild} />
    <td>
      {#if !collapsed}
        <div class="group-cell">
          <div class="section-buttons">
            <button class="copy-btn" onclick={copyAtoB}>Copy from A</button>
            <button class="copy-btn icon-btn" onclick={handleCopyB} title={copiedB ? "Copied!" : "Copy to clipboard"}>
              <img src={copiedB ? "/check.svg" : "/copy.svg"} alt="" width="14" height="14" />
            </button>
            <button
              class={["copy-btn icon-btn", { active: pasteTarget === "b" }]}
              onclick={() => (pasteTarget = pasteTarget === "b" ? null : "b")}
              title="Paste from clipboard">
              <img src="/paste.svg" alt="" width="14" height="14" />
            </button>
          </div>
          {#if pasteTarget === "b"}
            <ClipboardPasteInput build="b" {sectionTag} {onPaste} />
          {/if}
        </div>
      {/if}
    </td>
  {/if}
</tr>

<style>
  .section-buttons {
    display: flex;
    gap: 0.25rem;
    align-items: center;
  }

  .icon-btn {
    margin-left: auto;
    padding: 0.15rem;
    display: inline-flex;
    align-items: center;
    justify-content: center;
  }

  .icon-btn + .icon-btn {
    margin-left: 0;
  }

  .icon-btn img {
    filter: var(--icon-filter-muted);
  }

  .icon-btn:hover img,
  .icon-btn.active img {
    filter: var(--icon-filter);
  }
</style>
