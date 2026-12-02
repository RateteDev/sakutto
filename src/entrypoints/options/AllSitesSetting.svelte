<script lang="ts">
  import { onMount } from 'svelte';
  import { browser } from 'wxt/browser';
  import { t } from '@/shared/i18n';
  import {
    hasAllSitesAccess,
    requestAllSitesAccess,
    revokeAllSitesAccess,
    syncAllSitesContentScripts,
  } from '@/dom/all-sites';

  interface Props {
    onPermissionDenied?: () => void;
  }

  let { onPermissionDenied }: Props = $props();

  let allSitesGranted = $state<boolean | null>(null);
  let allSitesDenied = $state(false);

  async function refreshAllSitesGrant(): Promise<void> {
    allSitesGranted = await hasAllSitesAccess();
  }

  function setAllSites(event: Event): void {
    const input = event.currentTarget as HTMLInputElement;
    allSitesDenied = false;
    void (async () => {
      // User gesture: requestAllSitesAccess must call permissions.request with no prior pause.
      if (input.checked) {
        const granted = await requestAllSitesAccess();
        if (!granted) {
          input.checked = false;
          allSitesGranted = false;
          allSitesDenied = true;
          onPermissionDenied?.();
          return;
        }
        // The control stands for working all-sites access: report it on only once the
        // registration for future pages has actually completed.
        await syncAllSitesContentScripts();
        allSitesGranted = true;
        return;
      }
      // Removes only the two broad origins; site, mail, caption, and local-server origins stay.
      await revokeAllSitesAccess();
      await syncAllSitesContentScripts();
      allSitesGranted = false;
    })();
  }

  onMount(() => {
    void refreshAllSitesGrant();
    // The live permission is the source of truth: a revoke from the browser's extension
    // settings must show here without any prompt or stored flag.
    const onChanged = () => {
      void refreshAllSitesGrant();
    };
    browser.permissions.onAdded?.addListener(onChanged);
    browser.permissions.onRemoved?.addListener(onChanged);
    return () => {
      browser.permissions.onAdded?.removeListener(onChanged);
      browser.permissions.onRemoved?.removeListener(onChanged);
    };
  });
</script>

<div class="setting" id="all-sites">
  <label class="setting-text" for="all-sites-switch">
    <span class="setting-label">{t('allSitesSetting')}</span>
    <span class="setting-desc">{t('allSitesSettingHelp')}</span>
  </label>
  <input
    id="all-sites-switch"
    class="switch"
    type="checkbox"
    role="switch"
    data-sakutto="all-sites"
    checked={allSitesGranted === true}
    onchange={setAllSites}
  />
  {#if allSitesDenied}
    <p class="setting-error" role="alert" data-sakutto="all-sites-denied">
      {t('allSitesPermissionDenied')}
    </p>
  {/if}
</div>
