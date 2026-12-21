<script lang="ts">
  import { unpackSection, type SectionTag } from "@lib/damage-calc/section-clipboard";

  let {
    sectionTag,
    pasteTarget,
    showSecondBuild,
    onPaste,
  }: {
    sectionTag: SectionTag;
    pasteTarget: "a" | "b";
    showSecondBuild: boolean;
    onPaste: (data: unknown) => void;
  } = $props();

  let inputEl: HTMLInputElement | undefined = $state();

  function handleInput(e: Event) {
    const value = (e.target as HTMLInputElement).value.trim();
    if (!value) return;
    const data = unpackSection(value, sectionTag);
    if (data !== null) onPaste(data);
  }

  $effect(() => {
    inputEl?.focus();
  });
</script>

<tr>
  <td></td>
  {#if pasteTarget === "a"}
    <td>
      <div class="slot">
        <input
          bind:this={inputEl}
          type="text"
          class="paste-input input-a"
          placeholder="Paste here…"
          oninput={handleInput} />
      </div>
    </td>
    {#if showSecondBuild}<td></td>{/if}
  {:else}
    <td></td>
    <td>
      <div class="slot">
        <input
          bind:this={inputEl}
          type="text"
          class="paste-input input-b"
          placeholder="Paste here…"
          oninput={handleInput} />
      </div>
    </td>
  {/if}
</tr>

<style>
  .paste-input {
    font-size: 0.8rem;
    border: 1px dashed var(--input-border);
  }
</style>
