<script lang="ts">
  import LabelCell from "@components/build-panel/LabelCell.svelte";
  import SectionCopyPasteButtons from "@components/build-panel/SectionCopyPasteButtons.svelte";
  import FuzzySelect from "@components/FuzzySelect.svelte";
  import RemoveButton from "@components/RemoveButton.svelte";
  import { allShields } from "@data/shields";
  import { allAmmo, allWeapons } from "@data/weapons";
  import type { Build } from "@lib/damage-calc/build-state";
  import { packSection, SECTION_TAG } from "@lib/damage-calc/section-clipboard";
  import { compactWeapon, expandWeapon } from "@lib/damage-calc/url-pack";
  import BuildTable from "./BuildTable.svelte";

  let {
    buildA = $bindable(),
    buildB = $bindable(),
    showSecondBuild,
    collapsed = $bindable(false),
  }: {
    buildA: Build;
    buildB: Build;
    showSecondBuild: boolean;
    collapsed: boolean;
  } = $props();

  const weaponRegistry = new Map(allWeapons.map((w) => [w.id, w]));
  const ammoRegistry = new Map(allAmmo.map((a) => [a.id, a]));
  const shieldRegistry = new Map(allShields.map((s) => [s.id, s]));

  let weaponsForA = $derived(
    allWeapons
      .filter((i) => i.vocations.includes(buildA.stats.vocation))
      .sort((a, b) => a.vocations.length - b.vocations.length),
  );
  let weaponsForB = $derived(
    allWeapons
      .filter((i) => i.vocations.includes(buildB.stats.vocation))
      .sort((a, b) => a.vocations.length - b.vocations.length),
  );

  let weaponA = $derived(weaponRegistry.get(buildA.weapon.id));
  let weaponB = $derived(weaponRegistry.get(buildB.weapon.id));

  let availableAmmoA = $derived(weaponA?.ammo ? allAmmo.filter((a) => a.type === weaponA.ammo) : []);
  let availableAmmoB = $derived(weaponB?.ammo ? allAmmo.filter((a) => a.type === weaponB.ammo) : []);

  let ammoA = $derived(buildA.weapon.ammoId ? ammoRegistry.get(buildA.weapon.ammoId) : undefined);
  let ammoB = $derived(buildB.weapon.ammoId ? ammoRegistry.get(buildB.weapon.ammoId) : undefined);

  let canShieldA = $derived(weaponA?.hands === "one");
  let canShieldB = $derived(weaponB?.hands === "one");

  let shieldA = $derived(buildA.weapon.shieldId ? shieldRegistry.get(buildA.weapon.shieldId) : undefined);
  let shieldB = $derived(buildB.weapon.shieldId ? shieldRegistry.get(buildB.weapon.shieldId) : undefined);

  let weaponDiffers = $derived(showSecondBuild && buildA.weapon.id !== buildB.weapon.id);
  let ammoDiffers = $derived(showSecondBuild && (buildA.weapon.ammoId ?? null) !== (buildB.weapon.ammoId ?? null));
  let shieldDiffers = $derived(
    showSecondBuild && (buildA.weapon.shieldId ?? null) !== (buildB.weapon.shieldId ?? null),
  );

  function setWeaponA(id: number) {
    const weapon = weaponRegistry.get(id);
    const currentAmmo = buildA.weapon.ammoId ? ammoRegistry.get(buildA.weapon.ammoId) : null;
    const keepAmmo = weapon?.ammo && currentAmmo && currentAmmo.type === weapon.ammo;
    const keepShield = weapon?.hands === "one";
    buildA = {
      ...buildA,
      weapon: {
        id,
        ammoId: keepAmmo ? buildA.weapon.ammoId : undefined,
        shieldId: keepShield ? buildA.weapon.shieldId : undefined,
      },
    };
  }

  function setWeaponB(id: number) {
    const weapon = weaponRegistry.get(id);
    const currentAmmo = buildB.weapon.ammoId ? ammoRegistry.get(buildB.weapon.ammoId) : null;
    const keepAmmo = weapon?.ammo && currentAmmo && currentAmmo.type === weapon.ammo;
    const keepShield = weapon?.hands === "one";
    buildB = {
      ...buildB,
      weapon: {
        id,
        ammoId: keepAmmo ? buildB.weapon.ammoId : undefined,
        shieldId: keepShield ? buildB.weapon.shieldId : undefined,
      },
    };
  }

  function setAmmoA(id: number) {
    buildA = { ...buildA, weapon: { ...buildA.weapon, ammoId: id } };
  }

  function setAmmoB(id: number) {
    buildB = { ...buildB, weapon: { ...buildB.weapon, ammoId: id } };
  }

  function setShieldA(id: number) {
    buildA = { ...buildA, weapon: { ...buildA.weapon, shieldId: id } };
  }

  function setShieldB(id: number) {
    buildB = { ...buildB, weapon: { ...buildB.weapon, shieldId: id } };
  }

  function clearWeaponA() {
    buildA = { ...buildA, weapon: { id: 1, ammoId: undefined } };
  }

  function clearWeaponB() {
    buildB = { ...buildB, weapon: { id: 1, ammoId: undefined } };
  }

  function clearAmmoA() {
    buildA = { ...buildA, weapon: { ...buildA.weapon, ammoId: undefined } };
  }

  function clearAmmoB() {
    buildB = { ...buildB, weapon: { ...buildB.weapon, ammoId: undefined } };
  }

  function clearShieldA() {
    buildA = { ...buildA, weapon: { ...buildA.weapon, shieldId: undefined } };
  }

  function clearShieldB() {
    buildB = { ...buildB, weapon: { ...buildB.weapon, shieldId: undefined } };
  }

  function copyAtoB() {
    buildB = { ...buildB, weapon: { ...buildA.weapon } };
  }
  function copyBtoA() {
    buildA = { ...buildA, weapon: { ...buildB.weapon } };
  }

  function onCopyA(): string {
    return packSection(SECTION_TAG.weapon, compactWeapon(buildA.weapon));
  }
  function onCopyB(): string {
    return packSection(SECTION_TAG.weapon, compactWeapon(buildB.weapon));
  }

  let pasteTarget: "a" | "b" | null = $state(null);

  function handlePaste(data: unknown) {
    const weapon = expandWeapon(data as any);
    if (pasteTarget === "a") {
      buildA = { ...buildA, weapon };
    } else {
      buildB = { ...buildB, weapon };
    }
    pasteTarget = null;
  }
</script>

{#snippet itemPicker(
  buildId: "a" | "b",
  selectType: string,
  all: { id: number; name: string }[],
  selected: { id: number; name: string } | undefined,
  onAdd: (id: number) => void,
  onRemove?: () => void,
)}
  <div class="group-cell">
    <FuzzySelect {selectType} build={buildId} {all} selectedIds={[]} {onAdd} />
    {#if selected}
      <div class="selected-item">
        <span class="selected-name selected-name-{buildId}">{selected.name}</span>
        {#if onRemove}
          <RemoveButton onclick={onRemove} />
        {/if}
      </div>
    {/if}
  </div>
{/snippet}

<BuildTable title="Weapon" tableClass="fixed-width-table" {showSecondBuild} bind:collapsed>
  <SectionCopyPasteButtons
    sectionTag={SECTION_TAG.weapon}
    {showSecondBuild}
    {collapsed}
    {copyAtoB}
    {copyBtoA}
    {onCopyA}
    {onCopyB}
    onPaste={handlePaste}
    bind:pasteTarget />

  {#if !collapsed}
    <tr class={["group-start", { diff: weaponDiffers }]}>
      <LabelCell build="a" {showSecondBuild} />
      <td class="item-cell">
        {@render itemPicker(
          "a",
          "weapons",
          weaponsForA,
          weaponA,
          setWeaponA,
          weaponA?.id !== 1 ? clearWeaponA : undefined,
        )}
      </td>
      {#if showSecondBuild}
        <LabelCell build="b" {showSecondBuild} />
        <td class="item-cell">
          {@render itemPicker(
            "b",
            "weapons",
            weaponsForB,
            weaponB,
            setWeaponB,
            weaponB?.id !== 1 ? clearWeaponB : undefined,
          )}
        </td>
      {/if}
    </tr>

    {#if weaponA?.ammo || (showSecondBuild && weaponB?.ammo)}
      <tr class={["group-start", { diff: ammoDiffers }]}>
        <LabelCell build="a" {showSecondBuild} />
        <td class="item-cell">
          {#if weaponA?.ammo}
            {@render itemPicker("a", "ammo", availableAmmoA, ammoA, setAmmoA, clearAmmoA)}
          {/if}
        </td>
        {#if showSecondBuild}
          <LabelCell build="b" {showSecondBuild} />
          <td class="item-cell">
            {#if weaponB?.ammo}
              {@render itemPicker("b", "ammo", availableAmmoB, ammoB, setAmmoB, clearAmmoB)}
            {/if}
          </td>
        {/if}
      </tr>
    {/if}

    {#if canShieldA || (showSecondBuild && canShieldB)}
      <tr class={["group-start", { diff: shieldDiffers }]}>
        <LabelCell build="a" {showSecondBuild} />
        <td class="item-cell">
          {#if canShieldA}
            {@render itemPicker("a", "shields", allShields, shieldA, setShieldA, clearShieldA)}
          {/if}
        </td>
        {#if showSecondBuild}
          <LabelCell build="b" {showSecondBuild} />
          <td class="item-cell">
            {#if canShieldB}
              {@render itemPicker("b", "shields", allShields, shieldB, setShieldB, clearShieldB)}
            {/if}
          </td>
        {/if}
      </tr>
    {/if}
  {/if}
</BuildTable>

<style>
  .item-cell {
    vertical-align: top;
  }

  .selected-item {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 0.5rem;
  }

  .selected-name {
    min-width: 0;
    overflow-wrap: anywhere;
    text-decoration-line: underline;
    text-decoration-thickness: 0.1rem;
  }
  .selected-name-a {
    text-decoration-color: var(--build-a-border);
  }
  .selected-name-b {
    text-decoration-color: var(--build-b-border);
  }
</style>
