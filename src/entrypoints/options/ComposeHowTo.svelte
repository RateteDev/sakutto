<script lang="ts">
  import { t } from '@/shared/i18n';

  interface Props {
    uiLanguage: string;
  }

  let { uiLanguage }: Props = $props();

  let howTo = $state<HTMLDialogElement>();
  const howToVideo = $derived(
    `/help/compose-${uiLanguage.toLowerCase().startsWith('ja') ? 'ja' : 'en'}.webm`,
  );
</script>

<button class="how-to-open" type="button" onclick={() => howTo?.showModal()}>
  <svg viewBox="0 0 24 24" aria-hidden="true">
    <path d="M12 2a10 10 0 1 0 0 20 10 10 0 1 0 0-20" />
    <path d="M10 8l6 4-6 4z" />
  </svg>
  {t('composeHowToWatch')}
</button>

<dialog
  class="options-dialog how-to"
  bind:this={howTo}
  aria-label={t('composeHowToWatch')}
  onclick={(event) => {
    if (event.target === howTo) howTo?.close();
  }}
>
  <video src={howToVideo} autoplay loop muted playsinline width="600" height="240"></video>
  <form class="dialog-actions" method="dialog">
    <button class="button secondary">{t('close')}</button>
  </form>
</dialog>

<style>
  .how-to-open {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    min-height: 32px;
    margin-inline-end: calc(-1 * var(--space-2));
    padding: 0 var(--space-2);
    border: none;
    border-radius: var(--radius-sm);
    background: none;
    color: var(--accent-strong);
    font: inherit;
    font-size: 13px;
    font-weight: 600;
    cursor: pointer;
  }

  .how-to-open:hover {
    background: var(--surface-muted);
  }

  .how-to-open svg {
    width: 18px;
    height: 18px;
    fill: none;
    stroke: currentColor;
    stroke-width: 2;
    stroke-linecap: round;
    stroke-linejoin: round;
  }

  .how-to {
    width: min(680px, calc(100vw - 32px));
  }

  .how-to video {
    display: block;
    width: 100%;
    height: auto;
    border-radius: var(--radius-sm);
  }

</style>
