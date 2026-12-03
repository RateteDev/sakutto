<script lang="ts">
  import { t } from '@/shared/i18n';
  import { JA_EASY_TARGET } from '@/shared/languages';
  import {
    TRANSLATION_POPUP_SIZE_MAX,
    TRANSLATION_POPUP_SIZE_MIN,
    normalizePlainTextLineBreaks,
    normalizeTranslationPopupSize,
    normalizeTranslationReveal,
    type Settings,
    type SettingsPatch,
  } from '@/shared/settings';
  import LanguageField from '@/ui/LanguageField.svelte';

  interface Props {
    settings: Settings;
    uiLanguage: string;
    onChange: (patch: SettingsPatch) => void;
  }

  let { settings, uiLanguage, onChange }: Props = $props();

  let popupPreviewSize = $derived(settings.translationPopupSize);
  const popupPreviewFontPx = $derived((popupPreviewSize / 100) * 12);

  function updateTranslationPopupSize(event: Event) {
    const input = event.currentTarget as HTMLInputElement;
    const size = normalizeTranslationPopupSize(input.value);
    popupPreviewSize = size;
    onChange({ translationPopupSize: size });
  }
</script>

<div class="group">
  <div class="setting">
    <div class="setting-text">
      <span class="setting-label">{t('targetLanguageLabel')}</span>
    </div>
    <div class="setting-control language">
      <LanguageField
        value={settings.targetLanguage}
        {uiLanguage}
        onChange={(targetLanguage) => onChange({ targetLanguage })}
      />
    </div>
  </div>

  {#if settings.targetLanguage === 'ja' || settings.targetLanguage === JA_EASY_TARGET}
    <div class="setting">
      <span class="setting-label" id="form-label">{t('formalityLabel')}</span>
      <div class="seg" role="radiogroup" aria-labelledby="form-label">
        {#each ['polite', 'plain'] as const as value (value)}
          <label>
            <input
              type="radio"
              name="sakutto-form"
              {value}
              checked={settings.form === value}
              onchange={() => onChange({ form: value })}
            />
            {t(value === 'polite' ? 'formalityPolite' : 'formalityPlain')}
          </label>
        {/each}
      </div>
    </div>
  {/if}

  <div class="setting">
    <span class="setting-label" id="display-label">{t('displayLabel')}</span>
    <div class="seg" role="radiogroup" aria-labelledby="display-label">
      {#each ['replace', 'bilingual'] as const as value (value)}
        <label>
          <input
            type="radio"
            name="sakutto-display"
            {value}
            checked={settings.display === value}
            onchange={() => onChange({ display: value })}
          />
          {t(value === 'replace' ? 'displayReplace' : 'displayBilingual')}
        </label>
      {/each}
    </div>
  </div>

  <div class="setting">
    <div class="setting-text">
      <span class="setting-label" id="pace-label">{t('paceLabel')}</span>
    </div>
    <div class="seg" role="radiogroup" aria-labelledby="pace-label">
      {#each ['quality', 'fast'] as const as value (value)}
        <label>
          <input
            type="radio"
            name="sakutto-pace"
            {value}
            checked={settings.pace === value}
            onchange={() => onChange({ pace: value })}
          />
          {t(value === 'quality' ? 'paceQuality' : 'paceFast')}
        </label>
      {/each}
    </div>
  </div>

  <div class="setting" data-sakutto="translation-reveal">
    <div class="setting-text">
      <label class="setting-label" for="translation-reveal">{t('translationRevealLabel')}</label>
    </div>
    <div class="setting-control">
      <select
        id="translation-reveal"
        value={settings.translationReveal}
        onchange={(event) =>
          onChange({
            translationReveal: normalizeTranslationReveal(
              (event.currentTarget as HTMLSelectElement).value,
            ),
          })}
      >
        <option value="sentence">{t('translationRevealSentence')}</option>
        <option value="smooth">{t('translationRevealSmooth')}</option>
        <option value="stream">{t('translationRevealStream')}</option>
      </select>
    </div>
  </div>

  <div class="setting" data-sakutto="plain-text-line-breaks">
    <div class="setting-text">
      <label class="setting-label" for="plain-text-line-breaks">
        {t('plainTextLineBreaksLabel')}
      </label>
    </div>
    <div class="setting-control">
      <select
        id="plain-text-line-breaks"
        value={settings.plainTextLineBreaks}
        onchange={(event) =>
          onChange({
            plainTextLineBreaks: normalizePlainTextLineBreaks(
              (event.currentTarget as HTMLSelectElement).value,
            ),
          })}
      >
        <option value="none">{t('plainTextLineBreaksNone')}</option>
        <option value="keep">{t('plainTextLineBreaksKeep')}</option>
        <option value="blank">{t('plainTextLineBreaksBlank')}</option>
        <option value="wider">{t('plainTextLineBreaksWider')}</option>
      </select>
    </div>
  </div>

  <div class="setting stack" data-sakutto="translation-popup-size">
    <div class="setting-text">
      <span class="setting-label">{t('translationPopupSizeLabel')}</span>
    </div>
    <div class="popup-size-body">
      <div class="popup-size-control">
        <input
          id="translation-popup-size-slider"
          type="range"
          min={TRANSLATION_POPUP_SIZE_MIN}
          max={TRANSLATION_POPUP_SIZE_MAX}
          step="1"
          value={settings.translationPopupSize}
          aria-label={t('translationPopupSizeLabel')}
          data-sakutto="translation-popup-size-slider"
          oninput={updateTranslationPopupSize}
        />
        <span class="popup-size-value" aria-hidden="true">{popupPreviewSize}%</span>
      </div>
      <div class="popup-preview" aria-hidden="true">
        <div class="popup-preview-card" style:font-size="{popupPreviewFontPx}px">
          <p class="popup-preview-kicker">{t('optionsPopupPreviewKicker')}</p>
          <p class="popup-preview-body">{t('optionsPopupPreviewBody')}</p>
          <p class="popup-preview-note">PLaMo</p>
        </div>
      </div>
    </div>
  </div>
</div>

<style>
  .language :global(.field) {
    display: block;
  }

  .language :global(.field > span) {
    position: absolute;
    width: 1px;
    height: 1px;
    overflow: hidden;
    clip: rect(0 0 0 0);
  }

  .language :global(select) {
    display: block;
    width: 240px;
    padding: 7px 9px;
    border: 1px solid var(--border);
    border-radius: var(--radius-sm);
    background: var(--surface);
    color: var(--text);
  }

  .popup-size-value {
    min-width: 4ch;
    color: var(--muted);
    font-variant-numeric: tabular-nums;
    text-align: right;
  }

  .popup-size-body {
    display: grid;
    grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
    align-items: center;
    gap: var(--space-5);
  }

  .popup-size-control {
    display: flex;
    align-items: center;
    gap: var(--space-3);
    min-width: 0;
  }

  .popup-size-control input[type='range'] {
    flex: 1;
    min-width: 0;
  }

  .popup-preview {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 96px;
    padding: 4px;
  }

  .popup-preview-card {
    max-width: 100%;
    padding: 8px 10px;
    border: 1px solid var(--hairline);
    border-radius: 10px;
    background: var(--surface);
    color: var(--text);
    font-family: 'Segoe UI', 'Hiragino Sans', 'Noto Sans JP', sans-serif;
    line-height: 1.45;
    box-shadow: 0 8px 24px rgb(15 23 32 / 12%);
  }

  .popup-preview-kicker,
  .popup-preview-body,
  .popup-preview-note {
    margin: 0;
  }

  .popup-preview-kicker,
  .popup-preview-note {
    color: var(--muted);
    font-size: 0.8333em;
  }

  .popup-preview-kicker {
    margin-bottom: 4px;
    font-weight: 700;
  }

  .popup-preview-note {
    margin-top: 6px;
  }

  input[type='range'] {
    width: 100%;
  }

  @media (max-width: 640px) {
    .popup-size-body {
      grid-template-columns: minmax(0, 1fr) auto;
      gap: var(--space-2);
    }
  }
</style>
