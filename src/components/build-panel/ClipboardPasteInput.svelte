<script lang="ts">
  import { unpackSection, type SectionTag } from "@lib/damage-calc/section-clipboard";

  let {
    build,
    sectionTag,
    onPaste,
  }: {
    build: "a" | "b";
    sectionTag: SectionTag;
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

<div class="slot">
  <input
    bind:this={inputEl}
    type="text"
    class="paste-input input-{build}"
    placeholder="Paste here…"
    oninput={handleInput} />
</div>

<style>
  .paste-input {
    font-size: 0.8rem;
    border: 1px dashed var(--input-border);
  }
</style>
