<script lang="ts">
  import { t } from '@/shared/i18n';
  import {
    JA_EASY_TARGET,
    isTargetLanguage,
    SUPPORTED_LANGUAGES,
    type TargetLanguage,
  } from '@/shared/languages';
  import {
    COMPOSE_PLACEMENTS,
    isComposePlacement,
    type Settings,
    type SettingsPatch,
  } from '@/shared/settings';
  import { displayTargetLanguage } from '@/ui/language-label';

  interface Props {
    settings: Settings;
    uiLanguage: string;
    onChange: (patch: SettingsPatch) => void;
  }

  let { settings, uiLanguage, onChange }: Props = $props();

  const placementLabels = {
    above: 'composePlacementAbove',
    below: 'composePlacementBelow',
    corner: 'composePlacementCorner',
    free: 'composePlacementFree',
  } as const;

  function updateComposeTarget(event: Event) {
    const select = event.currentTarget as HTMLSelectElement;
    if (select.value.length === 0) {
      onChange({ composeTargetLanguage: null });
      return;
    }
    if (!isTargetLanguage(select.value)) return;
    onChange({ composeTargetLanguage: select.value as TargetLanguage });
  }

  function updateComposePlacement(event: Event) {
    const select = event.currentTarget as HTMLSelectElement;
    if (!isComposePlacement(select.value)) return;
    onChange({ composePlacement: select.value });
  }
</script>

<div class="group">
  <label class="setting">
    <span class="setting-text">
      <span class="setting-label">{t('composeIconSetting')}</span>
    </span>
    <input
      class="switch"
      type="checkbox"
      role="switch"
      checked={settings.composeIcon}
      onchange={(event) =>
        onChange({ composeIcon: (event.currentTarget as HTMLInputElement).checked })}
    />
  </label>

  <div class="setting">
    <div class="setting-text">
      <label class="setting-label" for="compose-target">{t('composeTargetSetting')}</label>
    </div>
    <div class="setting-control">
      <select
        id="compose-target"
        value={settings.composeTargetLanguage ?? ''}
        onchange={updateComposeTarget}
      >
        <option value="">{t('composeTargetAuto')}</option>
        {#each [...SUPPORTED_LANGUAGES.slice(0, 1), JA_EASY_TARGET, ...SUPPORTED_LANGUAGES.slice(1)] as language (language)}
          <option value={language}>{displayTargetLanguage(language, uiLanguage)}</option>
        {/each}
      </select>
    </div>
  </div>

  <label class="setting">
    <span class="setting-text">
      <span class="setting-label">{t('composeInstantSetting')}</span>
    </span>
    <input
      class="switch"
      type="checkbox"
      role="switch"
      checked={settings.composeInstantReplace}
      onchange={(event) =>
        onChange({ composeInstantReplace: (event.currentTarget as HTMLInputElement).checked })}
    />
  </label>

  <div class="setting">
    <div class="setting-text">
      <label class="setting-label" for="compose-placement">{t('composePlacementSetting')}</label>
    </div>
    <div class="setting-control">
      <select
        id="compose-placement"
        value={settings.composePlacement}
        onchange={updateComposePlacement}
      >
        {#each COMPOSE_PLACEMENTS as placement (placement)}
          <option value={placement}>{t(placementLabels[placement])}</option>
        {/each}
      </select>
    </div>
  </div>
</div>
