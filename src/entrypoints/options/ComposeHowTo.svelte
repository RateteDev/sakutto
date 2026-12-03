<script lang="ts">
  import { t } from '@/shared/i18n';
  import LineIcon from '@/ui/LineIcon.svelte';
  import { LINE_ICONS } from '@/ui/line-icons';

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
  <LineIcon paths={LINE_ICONS.circlePlay} />
  <span class="icon-text">{t('composeHowToWatch')}</span>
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
