<script lang="ts">
  import { onMount, tick } from 'svelte';
  import { browser } from 'wxt/browser';
  import { SHARED_FOLDER_CHANGED_EVENT } from '@/engine/model/folder-offer';
  import { shouldHintBuiltInFallback } from '@/engine/model/suggestion';
  import type { GlossaryEntry } from '@sakutto/core/engine/types';
  import type { SiteAuto, SiteRule } from '@/dom/sites';
  import {
    deleteSiteRule,
    loadSiteRules,
    pageHost,
    saveSiteRule,
    subscribeSiteRules,
  } from '@/dom/sites';
  import type { EngineCapabilities } from '@/shared/capabilities';
  import type { EngineStatus } from '@/shared/engine-status';
  import { hasBuiltInTranslatorUi, isFirefoxBuild } from '@/shared/browser';
  import { openOrFocusExtensionTab } from '@/shared/extension-tabs';
  import { currentUiLanguage, t, tForBrowser, type MessageKey } from '@/shared/i18n';
  import {
    requestCacheClear,
    requestEngineCapabilities,
    isModelProgressMessage,
    requestEngineStatus,
    requestEngineTier,
    requestQualitySample,
  } from '@/shared/messages';
  import { FOLDER_PERMISSION_ERROR } from '@/engine/model/folder-permission';
  import type { QualitySample } from '@/shared/quality';
  import { PLAMO_OFFICIAL_LINKS, PROJECT_LINKS } from '@/shared/plamo-license';
  import type { IdleMinutes, Settings, SettingsPatch, TierPreference } from '@/shared/settings';
  import { isIdleMinutes, isTierPreference } from '@/shared/settings';
  import type { TargetLanguage } from '@/shared/languages';
  import { settleCaptionEnableIntent } from '@/captions/sites';
  import { loadSettings, saveSettings, subscribeSettings } from '@/shared/storage';
  import EngineStatusView from '@/ui/EngineStatus.svelte';
  import GpuDiagnosticView from '@/ui/GpuDiagnostic.svelte';
  import LanguageField from '@/ui/LanguageField.svelte';
  import GlossaryEditor from '@/ui/GlossaryEditor.svelte';
  import ModelFolderSettings from '@/ui/ModelFolderSettings.svelte';
  import LineIcon from '@/ui/LineIcon.svelte';
  import { LINE_ICONS } from '@/ui/line-icons';
  import ModelManager from '@/ui/ModelManager.svelte';
  import { runtimeLabel } from '@/ui/runtime-label';
  import ShortcutSettings from '@/ui/ShortcutSettings.svelte';
  import LocalServerSettings from '@/ui/LocalServerSettings.svelte';
  import AllSitesSetting from './AllSitesSetting.svelte';
  import CaptionSettings from './CaptionSettings.svelte';
  import ComposeHowTo from './ComposeHowTo.svelte';
  import ComposeSettings from './ComposeSettings.svelte';
  import MailSettings from './MailSettings.svelte';
  import TranslationSettings from './TranslationSettings.svelte';

  type SettingsError = 'load' | 'save' | null;
  type CacheState = 'cleared' | 'failed' | null;

  const licenseLinks = {
    plamoJa: browser.runtime.getURL('/licenses/PLaMo-Community-License-ja.txt'),
    plamoEn: browser.runtime.getURL('/licenses/PLaMo-Community-License-en.txt'),
    mit: browser.runtime.getURL('/licenses/LICENSE.txt'),
    notice: browser.runtime.getURL('/licenses/NOTICE.txt'),
  };

  const ICONS = {
    translate: ['m5 8 6 6', 'm4 14 6-6 2-3', 'M2 5h12', 'M7 2h1', 'm22 22-5-10-5 10', 'M14 18h6'],
    sites: [
      'M12 2a10 10 0 1 0 0 20 10 10 0 1 0 0-20',
      'M12 2a14.5 14.5 0 0 0 0 20 14.5 14.5 0 0 0 0-20',
      'M2 12h20',
    ],
    compose: [
      'M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z',
      'M7 8h10',
      'M7 12h6',
    ],
    mail: [
      'M4 4h16a2 2 0 0 1 2 2v12a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2z',
      'm22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7',
    ],
    captions: [
      'M5 5h14a2 2 0 0 1 2 2v10a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V7a2 2 0 0 1 2-2z',
      'M7 15h4',
      'M15 15h2',
      'M7 11h2',
      'M13 11h4',
    ],
    shortcuts: [
      'M4 4h16a2 2 0 0 1 2 2v12a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2z',
      'M6 8h.01',
      'M10 8h.01',
      'M14 8h.01',
      'M18 8h.01',
      'M8 12h.01',
      'M12 12h.01',
      'M16 12h.01',
      'M7 16h10',
    ],
    glossary: [
      'M2 3h6a4 4 0 0 1 4 4v14a3 3 0 0 0-3-3H2z',
      'M22 3h-6a4 4 0 0 0-4 4v14a3 3 0 0 1 3-3h7z',
    ],
    model: [
      'm7.5 4.27 9 5.15',
      'M21 8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16Z',
      'm3.3 7 8.7 5 8.7-5',
      'M12 22V12',
    ],
    engine: [
      'M6 4h12a2 2 0 0 1 2 2v12a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2z',
      'M9 9h6v6H9z',
      'M15 2v2',
      'M15 20v2',
      'M2 15h2',
      'M2 9h2',
      'M20 15h2',
      'M20 9h2',
      'M9 2v2',
      'M9 20v2',
    ],
    about: ['M12 2a10 10 0 1 0 0 20 10 10 0 1 0 0-20', 'M12 16v-4', 'M12 8h.01'],
  } as const;

  const SECTIONS = [
    { id: 's-translate', label: 'optionsNavTranslate', icon: ICONS.translate },
    { id: 's-sites', label: 'optionsNavSites', icon: ICONS.sites },
    { id: 's-compose', label: 'optionsNavCompose', icon: ICONS.compose },
    { id: 's-media', label: 'optionsNavMedia', icon: ICONS.mail },
    { id: 's-shortcuts', label: 'shortcutHeading', icon: ICONS.shortcuts },
    { id: 's-model', label: 'modelHeading', icon: ICONS.model },
    { id: 's-about', label: 'optionsNavAbout', icon: ICONS.about },
  ] as const satisfies readonly { id: string; label: MessageKey; icon: readonly string[] }[];

  const PANE_OF_ANCHOR: Readonly<Record<string, string>> = {
    'all-sites': 's-sites',
    'engine-settings': 's-model',
    'model-folder': 's-model',
  };

  const officialLinks = PLAMO_OFFICIAL_LINKS;
  const projectLinks = PROJECT_LINKS;

  let settings = $state<Settings | null>(null);
  let settingsError = $state<SettingsError>(null);
  let uiLanguage = $state(currentUiLanguage());
  let rules = $state<Record<string, SiteRule>>({});
  let loadId = 0;
  let hostInput = $state('');
  let hostError = $state(false);
  let glossaryScope = $state('global');
  let permissionError = $state(false);
  let engine = $state<EngineStatus | null>(null);
  let capabilities = $state<EngineCapabilities | null>(null);
  let capabilitiesFailed = $state(false);
  let quality = $state<QualitySample | null>(null);
  let cacheState = $state<CacheState>(null);
  let actionFailed = $state(false);
  let modelMissing = $state(false);
  let activeSection = $state<string>('s-translate');

  let siteList = $derived(
    Object.values(rules).sort((left, right) => left.host.localeCompare(right.host)),
  );
  let glossaryEntries = $derived(
    glossaryScope === 'global'
      ? (settings?.glossary ?? [])
      : (rules[glossaryScope]?.glossary ?? []),
  );
  let showSlow = $derived(
    hasBuiltInTranslatorUi() &&
      shouldHintBuiltInFallback(engine?.tier ?? null, quality?.milliseconds ?? null),
  );
  let engineLine = $derived.by(() => {
    const label = runtimeLabel({
      status: engine,
      pageSimple: false,
      targetLanguage: settings?.targetLanguage ?? 'en',
    });
    return t(label.key, label.substitutions);
  });

  async function updateSettings(patch: SettingsPatch) {
    try {
      settings = await saveSettings(patch);
      settingsError = null;
      if (
        patch.engineSource !== undefined ||
        patch.localServerParallel !== undefined ||
        patch.localServerUrl !== undefined
      ) {
        engine = await requestEngineStatus();
      }
    } catch {
      settingsError = 'save';
    }
  }

  async function loadStoredSettings() {
    try {
      settings = await loadSettings();
      settingsError = null;
    } catch {
      settingsError = 'load';
    }
  }

  /** A link such as the popup's `#all-sites` opens its pane and lands on the setting. */
  async function showLocationHash() {
    const id = decodeURIComponent(location.hash.slice(1));
    const pane = SECTIONS.some((section) => section.id === id) ? id : PANE_OF_ANCHOR[id];
    activeSection = pane ?? 's-translate';
    await tick();
    if (pane && pane !== id) document.getElementById(id)?.scrollIntoView();
    else window.scrollTo(0, 0);
  }

  async function loadRules() {
    const id = ++loadId;
    const next = await loadSiteRules();
    if (id === loadId) rules = next;
  }

  async function patchSite(host: string, patch: Partial<SiteRule>) {
    const current = rules[host];
    if (!current) return;
    await saveSiteRule({ ...current, ...patch, host });
    await loadRules();
  }

  async function changeAuto(host: string, auto: SiteAuto) {
    permissionError = false;
    if (auto === 'always') {
      const granted = await browser.permissions
        .request({ origins: [`https://${host}/*`, `http://${host}/*`] })
        .catch(() => false);
      if (!granted) {
        permissionError = true;
        return;
      }
    }
    const current = rules[host];
    if (!current) return;
    await saveSiteRule({ ...current, auto });
    await loadRules();
  }

  async function addSite() {
    const host = pageHost(`https://${hostInput.trim()}`);
    hostError = host === null;
    if (!host) return;
    const current = rules[host] ?? { host, auto: 'ask' as const };
    await saveSiteRule(current);
    hostInput = '';
    glossaryScope = host;
    await loadRules();
  }

  async function removeSite(host: string) {
    await deleteSiteRule(host);
    // The glossary editor cannot scope to a rule that no longer exists.
    if (glossaryScope === host) glossaryScope = 'global';
    await loadRules();
  }

  async function saveGlossary(entries: GlossaryEntry[]) {
    if (glossaryScope === 'global') {
      await updateSettings({ glossary: entries });
      return;
    }
    const current = rules[glossaryScope];
    if (!current) return;
    await saveSiteRule({ ...current, host: glossaryScope, glossary: entries });
    await loadRules();
  }

  async function changeTier(event: Event) {
    const select = event.currentTarget as HTMLSelectElement;
    if (!isTierPreference(select.value)) return;
    const tier: TierPreference = select.value;
    await updateSettings({ tier });
    await requestEngineTier(tier);
    engine = await requestEngineStatus();
  }

  async function changeIdle(event: Event) {
    const select = event.currentTarget as HTMLSelectElement;
    const minutes = Number(select.value);
    if (!isIdleMinutes(minutes)) return;
    const idleMinutes: IdleMinutes = minutes;
    await updateSettings({ idleMinutes });
  }

  async function clearCache() {
    cacheState = (await requestCacheClear()) ? 'cleared' : 'failed';
  }

  async function openOnboarding() {
    actionFailed = false;
    if ((await openOrFocusExtensionTab('/onboarding.html')) === null) actionFailed = true;
  }

  async function openTyped() {
    actionFailed = false;
    try {
      await browser.tabs.create({ url: browser.runtime.getURL('/typed.html') });
    } catch {
      actionFailed = true;
    }
  }

  onMount(() => {
    const unsubscribe = subscribeSettings((next) => {
      settings = next;
      settingsError = null;
    });
    const unsubscribeRules = subscribeSiteRules((next) => {
      rules = next;
    });
    void settleCaptionEnableIntent().then((settled) => {
      if (settled.applied) void loadStoredSettings();
    });
    void loadStoredSettings().then(showLocationHash);
    const onHashChange = () => void showLocationHash();
    window.addEventListener('hashchange', onHashChange);
    void loadRules();
    const refreshEngine = () => {
      void requestEngineStatus().then((status) => {
        if (status) engine = status;
      });
    };
    const onFolderChanged = () => {
      refreshEngine();
    };
    const onMessage = (message: unknown) => {
      if (!isModelProgressMessage(message)) return;
      if (
        message.status.error === FOLDER_PERMISSION_ERROR ||
        message.status.state === 'ready' ||
        message.status.state === 'loaded' ||
        message.status.state === 'loading'
      ) {
        refreshEngine();
      }
    };
    window.addEventListener(SHARED_FOLDER_CHANGED_EVENT, onFolderChanged);
    browser.runtime.onMessage.addListener(onMessage);
    refreshEngine();
    void requestEngineCapabilities().then((value) => {
      capabilities = value;
      capabilitiesFailed = value === null;
    });
    void requestQualitySample().then((sample) => {
      quality = sample;
    });
    return () => {
      unsubscribe();
      unsubscribeRules();
      window.removeEventListener('hashchange', onHashChange);
      window.removeEventListener(SHARED_FOLDER_CHANGED_EVENT, onFolderChanged);
      browser.runtime.onMessage.removeListener(onMessage);
    };
  });
</script>

<div class="page">
  <nav class="sidebar" aria-label={t('optionsNavLabel')}>
    <div class="brand">
      <img class="app-icon" src="/icon/48.png" alt="" width="28" height="28" />
      <h1 class="icon-text">{t('extensionShortName')}</h1>
    </div>
    <ul>
      {#each SECTIONS as section (section.id)}
        <li>
          <a href="#{section.id}" aria-current={activeSection === section.id ? 'page' : undefined}>
            <LineIcon paths={section.icon} size={18} />
            <span class="icon-text">{t(section.label)}</span>
          </a>
        </li>
      {/each}
    </ul>
    <ul class="sidebar-extra">
      <li>
        <button type="button" onclick={openTyped}>
          <LineIcon paths={['M4 7V4h16v3', 'M9 20h6', 'M12 4v16']} size={18} />
          <span class="grow icon-text">{t('optionsNavTyped')}</span>
          <LineIcon
            paths={[
              'M14 4h6v6',
              'M20 4l-9 9',
              'M18 14v5a1 1 0 0 1-1 1H5a1 1 0 0 1-1-1V7a1 1 0 0 1 1-1h5',
            ]}
            size={14}
          />
        </button>
      </li>
    </ul>
    {#if actionFailed}
      <p class="error" role="alert">{t('errorAction')}</p>
    {/if}
  </nav>

  <main class="content">
    {#if modelMissing && settings?.engineSource !== 'local-server'}
      <div class="prompt" role="status">
        <LineIcon
          paths={['M12 15V3', 'M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4', 'm7 10 5 5 5-5']}
          size={22}
        />
        <div class="prompt-text">
          <span class="prompt-title icon-text">{t('optionsModelMissing')}</span>
        </div>
        {#if activeSection !== 's-model'}
          <a class="button" href="#s-model">{t('optionsOpenModels')}</a>
        {/if}
      </div>
    {/if}
    {#if settingsError === 'save'}
      <p class="error" role="alert">{t('errorSaveSettings')}</p>
    {/if}
    {#if settingsError === 'load'}
      <div class="load-error">
        <p class="error" role="alert">{t('errorSettings')}</p>
        <button class="link-button" type="button" onclick={loadStoredSettings}>
          {t('retry')}
        </button>
      </div>
    {/if}

    <div class="pane" id="pane-s-translate" hidden={activeSection !== 's-translate'}>
      <section aria-labelledby="h-translate">
        <div class="section-head">
          <h2 id="h-translate">
            <LineIcon paths={ICONS.translate} size={18} /><span class="icon-text">
              {t('optionsNavTranslate')}
            </span>
          </h2>
        </div>
        {#if settings}
          <TranslationSettings {settings} {uiLanguage} onChange={updateSettings} />
        {:else if settingsError !== 'load'}
          <p class="muted">{t('statusChecking')}</p>
        {/if}
      </section>
      <section aria-labelledby="h-glossary">
        <div class="section-head">
          <h2 id="h-glossary">
            <LineIcon paths={ICONS.glossary} size={18} /><span class="icon-text">
              {t('glossaryHeading')}
            </span>
          </h2>
        </div>
        <div class="group">
          <div class="setting">
            <label class="setting-label" for="glossary-scope">{t('glossaryScopeLabel')}</label>
            <select id="glossary-scope" bind:value={glossaryScope}>
              <option value="global">{t('glossaryGlobal')}</option>
              {#each siteList as rule (rule.host)}
                <option value={rule.host}>{rule.host}</option>
              {/each}
            </select>
          </div>
          <div class="setting stack">
            <span class="setting-desc" id="glossary-help">{t('glossaryHelp')}</span>
            <GlossaryEditor
              entries={glossaryEntries}
              describedBy="glossary-help"
              onChange={(entries) => void saveGlossary(entries)}
            />
          </div>
        </div>
      </section>
    </div>

    <div class="pane" id="pane-s-sites" hidden={activeSection !== 's-sites'}>
      <section aria-labelledby="h-sites">
        <div class="section-head">
          <h2 id="h-sites">
            <LineIcon paths={ICONS.sites} size={18} /><span class="icon-text">
              {t('optionsNavSites')}
            </span>
          </h2>
        </div>
        <div class="group">
          <AllSitesSetting
            onPermissionDenied={() => {
              permissionError = true;
            }}
          />
          <div class="setting stack">
            <span class="setting-label">{t('siteRulesHeading')}</span>
            {#if siteList.length === 0}
              <p class="muted">{t('noSiteRules')}</p>
            {:else}
              <table class="sites">
                <thead>
                  <tr>
                    <th scope="col">{t('siteHostLabel')}</th>
                    <th scope="col">{t('targetLanguageLabel')}</th>
                    <th scope="col">{t('displayLabel')}</th>
                    <th scope="col">{t('siteRuleAutoLabel')}</th>
                    <th scope="col">
                      <span class="visually-hidden">{t('siteRuleRemove')}</span>
                    </th>
                  </tr>
                </thead>
                <tbody>
                  {#each siteList as rule (rule.host)}
                    <tr>
                      <th scope="row" class="site-host">{rule.host}</th>
                      <td class="site-language">
                        <LanguageField
                          value={rule.targetLanguage ?? settings?.targetLanguage ?? 'en'}
                          {uiLanguage}
                          onChange={(language: TargetLanguage) => {
                            void patchSite(rule.host, { targetLanguage: language });
                          }}
                        />
                      </td>
                      <td>
                        <select
                          aria-label={`${rule.host} ${t('displayLabel')}`}
                          value={rule.display ?? settings?.display ?? 'replace'}
                          onchange={(event) => {
                            const select = event.currentTarget as HTMLSelectElement;
                            void patchSite(rule.host, {
                              display: select.value === 'bilingual' ? 'bilingual' : 'replace',
                            });
                          }}
                        >
                          <option value="replace">{t('displayReplace')}</option>
                          <option value="bilingual">{t('displayBilingual')}</option>
                        </select>
                      </td>
                      <td>
                        <select
                          aria-label={`${rule.host} ${t('siteRuleAutoLabel')}`}
                          value={rule.auto}
                          onchange={(event) => {
                            const select = event.currentTarget as HTMLSelectElement;
                            const auto =
                              select.value === 'always' || select.value === 'never'
                                ? select.value
                                : 'ask';
                            void changeAuto(rule.host, auto);
                          }}
                        >
                          <option value="ask">{t('siteRuleAsk')}</option>
                          <option value="always">{t('siteRuleAlways')}</option>
                          <option value="never">{t('siteRuleNever')}</option>
                        </select>
                      </td>
                      <td>
                        <button
                          class="link-button site-remove"
                          type="button"
                          aria-label={`${rule.host} ${t('siteRuleRemove')}`}
                          onclick={() => {
                            void removeSite(rule.host);
                          }}
                        >
                          {t('siteRuleRemove')}
                        </button>
                      </td>
                    </tr>
                  {/each}
                </tbody>
              </table>
            {/if}
            {#if permissionError}
              <p class="error" role="alert">{t('errorPermission')}</p>
            {/if}
            <form
              class="add-site"
              onsubmit={(event) => {
                event.preventDefault();
                void addSite();
              }}
            >
              <input
                type="text"
                bind:value={hostInput}
                aria-label={t('siteHostLabel')}
                placeholder="example.com"
                autocomplete="off"
                spellcheck="false"
              />
              <button class="button secondary" type="submit">{t('glossaryAddSite')}</button>
            </form>
            {#if hostError}
              <p class="error" role="alert">{t('siteHostInvalid')}</p>
            {/if}
          </div>
        </div>
      </section>
    </div>

    <div class="pane" id="pane-s-compose" hidden={activeSection !== 's-compose'}>
      <section aria-labelledby="h-compose">
        <div class="section-head with-action">
          <h2 id="h-compose">
            <LineIcon paths={ICONS.compose} size={18} /><span class="icon-text">
              {t('optionsNavCompose')}
            </span>
          </h2>
          <ComposeHowTo {uiLanguage} />
        </div>
        {#if settings}
          <ComposeSettings {settings} {uiLanguage} onChange={updateSettings} />
        {/if}
      </section>
    </div>

    <div class="pane" id="pane-s-media" hidden={activeSection !== 's-media'}>
      <section aria-labelledby="h-mail">
        <div class="section-head">
          <h2 id="h-mail">
            <LineIcon paths={ICONS.mail} size={18} /><span class="icon-text">
              {t('optionsNavMail')}
            </span>
          </h2>
        </div>
        {#if settings}
          <MailSettings
            {settings}
            {uiLanguage}
            onChange={updateSettings}
            onPermissionDenied={() => {
              permissionError = true;
            }}
          />
        {/if}
      </section>
      <section aria-labelledby="h-captions">
        <div class="section-head">
          <h2 id="h-captions">
            <LineIcon paths={ICONS.captions} size={18} /><span class="icon-text">
              {t('optionsNavCaptions')}
            </span>
          </h2>
        </div>
        {#if settings}
          <CaptionSettings
            {settings}
            onChange={updateSettings}
            onPermissionDenied={() => {
              permissionError = true;
            }}
          />
        {/if}
      </section>
    </div>

    <div class="pane" id="pane-s-shortcuts" hidden={activeSection !== 's-shortcuts'}>
      <section aria-labelledby="h-shortcuts">
        <div class="section-head">
          <h2 id="h-shortcuts">
            <LineIcon paths={ICONS.shortcuts} size={18} /><span class="icon-text">
              {t('shortcutHeading')}
            </span>
          </h2>
        </div>
        <div class="group shortcuts">
          <ShortcutSettings
            enabled={settings?.shortcutsEnabled}
            onToggle={(command, on) => {
              void updateSettings({ shortcutsEnabled: { [command]: on } });
            }}
          />
        </div>
      </section>
    </div>

    <div class="pane" id="pane-s-model" hidden={activeSection !== 's-model'}>
      <section aria-labelledby="h-model">
        <div class="section-head">
          <h2 id="h-model">
            <LineIcon paths={ICONS.model} size={18} /><span class="icon-text">
              {t('modelHeading')}
            </span>
          </h2>
        </div>
        <ModelManager
          onMissingChange={(missing) => {
            modelMissing = missing;
          }}
        />
        <h3 class="block-title" id="h-storage">
          <LineIcon paths={LINE_ICONS.hardDrive} /><span class="icon-text">
            {t('modelStorageHeading')}
          </span>
        </h3>
        <div class="group padded" aria-labelledby="h-storage">
          <ModelFolderSettings />
          {#if showSlow}
            <p class="muted help">{t('slowDeviceHint')}</p>
          {/if}
          <div class="setting cache-row">
            <div class="setting-text">
              <span class="setting-label">{t('cacheLabel')}</span>
              {#if cacheState === 'cleared'}
                <span class="setting-desc" role="status">{t('cacheCleared')}</span>
              {:else if cacheState === 'failed'}
                <span class="error" role="alert">{t('cacheClearFailed')}</span>
              {/if}
            </div>
            <button class="button secondary" type="button" onclick={clearCache}>
              {t('cacheClear')}
            </button>
          </div>
        </div>
      </section>
      <section id="engine-settings" aria-labelledby="h-engine">
        <div class="section-head">
          <h2 id="h-engine">
            <LineIcon paths={ICONS.engine} size={18} /><span class="icon-text">
              {t('engineHeading')}
            </span>
          </h2>
        </div>
        <div class="group padded">
          {#if settings}
            {@const current = settings}
            <LocalServerSettings settings={current} onUpdate={updateSettings}>
              {#snippet builtin()}
                <div class="engine-rows">
                  <div class="setting">
                    <div class="setting-text">
                      <label class="setting-label" for="engine-tier">{t('tierLabel')}</label>
                    </div>
                    <select id="engine-tier" value={current.tier} onchange={changeTier}>
                      <option value="auto">{t('tierAuto')}</option>
                      <option value="g">{t('tierGpu')}</option>
                      {#if isFirefoxBuild()}
                        <option value="c1">{t('tierCpu1')}</option>
                      {:else}
                        <option value="c8">{t('tierCpu8')}</option>
                        <option value="c4">{t('tierCpu4')}</option>
                      {/if}
                    </select>
                  </div>
                  <div class="setting">
                    <label class="setting-label" for="engine-idle">{t('idleLabel')}</label>
                    <select
                      id="engine-idle"
                      value={String(current.idleMinutes)}
                      onchange={changeIdle}
                    >
                      <option value="1">{t('idle1')}</option>
                      <option value="5">{t('idle5')}</option>
                      <option value="15">{t('idle15')}</option>
                      <option value="0">{t('idleNever')}</option>
                    </select>
                  </div>
                </div>
              {/snippet}
            </LocalServerSettings>
          {/if}
          <details class="diag-fold more-info">
            <summary><span class="icon-text">{t('diagHeading')}</span></summary>
            {#if settings?.engineSource === 'local-server'}
              <dl class="diag">
                <div>
                  <dt>{t('diagBackend')}</dt>
                  <dd>{t('diagBackendLocalServer')}</dd>
                </div>
                <div>
                  <dt>{t('diagConcurrent')}</dt>
                  <dd>
                    {engine?.engineSource === 'local-server'
                      ? (engine.parallel ?? settings.localServerParallel)
                      : settings.localServerParallel}
                  </dd>
                </div>
              </dl>
            {:else}
              <dl class="diag">
                <div>
                  <dt>{t('diagRuntime')}</dt>
                  <dd class="runtime">{engineLine}</dd>
                </div>
                <div>
                  <dt>{t('diagBackend')}</dt>
                  <dd>
                    {engine?.backend === 'webgpu'
                      ? t('diagBackendGpu')
                      : engine?.backend === 'cpu-wasm'
                        ? t('diagBackendCpu')
                        : t('diagBackendUnknown')}
                  </dd>
                </div>
                <div>
                  <dt>{t('diagThreads')}</dt>
                  <dd>{engine?.threads ?? '—'}</dd>
                </div>
                <div>
                  <dt>{t('diagParallel')}</dt>
                  <dd>{engine?.parallel ?? '—'}</dd>
                </div>
              </dl>
              <p class="muted help">{t('diagRateHint')}</p>
              <EngineStatusView {capabilities} failed={capabilitiesFailed} detailed />
              <GpuDiagnosticView diagnostic={engine?.gpuDiagnostic} />
            {/if}
          </details>
        </div>
      </section>
    </div>

    <div class="pane" id="pane-s-about" hidden={activeSection !== 's-about'}>
      <section aria-labelledby="h-about">
        <div class="section-head">
          <h2 id="h-about">
            <LineIcon paths={ICONS.about} size={18} /><span class="icon-text">
              {t('optionsNavAbout')}
            </span>
          </h2>
        </div>
        <div class="group about">
          <div class="setting">
            <div class="setting-text">
              <span class="setting-label">{t('privacyHeading')}</span>
              <span class="setting-desc">{t('privacyBody')}</span>
            </div>
            <a
              class="button secondary"
              href={projectLinks.privacy}
              target="_blank"
              rel="noreferrer"
            >
              {t('privacyPolicyLink')}
            </a>
            <details class="more-info read-more">
              <summary><span class="icon-text">{t('optionsMore')}</span></summary>
              <p>{t('privacyBodyLocalServer')}</p>
              <p>{tForBrowser('privacyDestinations', 'privacyDestinationsFirefox')}</p>
            </details>
          </div>
          <div class="setting">
            <div class="setting-text">
              <span class="setting-label">{t('licensesHeading')}</span>
              <details class="more-info">
                <summary><span class="icon-text">{t('onboardingCommercialHeading')}</span></summary>
                <div class="terms">
                  <div>
                    <h4>{t('onboardingPersonalHeading')}</h4>
                    <p class="muted">{t('onboardingPersonalBody')}</p>
                  </div>
                  <div>
                    <h4>{t('onboardingCommercialHeading2')}</h4>
                    <p class="muted">{t('onboardingCommercialBody')}</p>
                    <ul class="conditions">
                      <li>{t('onboardingCommercialRegistration')}</li>
                      <li>{t('onboardingCommercialRevenue')}</li>
                    </ul>
                  </div>
                  <div>
                    <h4>{t('onboardingCommercialUnmetHeading')}</h4>
                    <p class="muted">{t('onboardingCommercialUnmetBody')}</p>
                  </div>
                  <p class="muted">{t('onboardingAgeNotice')}</p>
                  <p class="muted">{t('licenseModelNote')}</p>
                </div>
              </details>
              <details class="more-info">
                <summary><span class="icon-text">{t('onboardingOtherLicenses')}</span></summary>
                <ul class="links">
                  <li>
                    <a href={officialLinks.licenseJa} target="_blank" rel="noreferrer">
                      {t('plamoOfficialLicenseJa')}
                    </a>
                  </li>
                  <li>
                    <a href={officialLinks.licenseEn} target="_blank" rel="noreferrer">
                      {t('plamoOfficialLicenseEn')}
                    </a>
                  </li>
                  <li>
                    <a href={officialLinks.registration} target="_blank" rel="noreferrer">
                      {t('plamoRegistrationLink')}
                    </a>
                  </li>
                  <li>
                    <a href={licenseLinks.plamoJa} target="_blank" rel="noreferrer">
                      {t('licensePlaMoJa')}
                    </a>
                  </li>
                  <li>
                    <a href={licenseLinks.plamoEn} target="_blank" rel="noreferrer">
                      {t('licensePlaMoEn')}
                    </a>
                  </li>
                  <li>
                    <a href={licenseLinks.mit} target="_blank" rel="noreferrer">
                      {t('licenseMit')}
                    </a>
                  </li>
                  <li>
                    <a href={licenseLinks.notice} target="_blank" rel="noreferrer">
                      {t('licenseNotice')}
                    </a>
                  </li>
                </ul>
              </details>
            </div>
          </div>
          <div class="setting">
            <span class="setting-label">{t('sourceCodeLink')}</span>
            <a class="button secondary" href={projectLinks.source} target="_blank" rel="noreferrer">
              GitHub
            </a>
          </div>
          <div class="setting">
            <span class="setting-label">{t('optionsOnboardingLabel')}</span>
            <button class="button secondary" type="button" onclick={openOnboarding}>
              {t('optionsOpen')}
            </button>
          </div>
        </div>
      </section>
    </div>

    <footer class="footer">
      <p class="notice">{t('machineTranslationNotice')}</p>
      <p class="notice">{t('unofficialNotice')}</p>
    </footer>
  </main>
</div>

<style>
  .page {
    display: grid;
    grid-template-columns: 256px minmax(0, 1fr);
    min-height: 100vh;
  }

  .sidebar {
    position: sticky;
    top: 0;
    display: flex;
    flex-direction: column;
    gap: var(--space-2);
    height: 100vh;
    padding: var(--space-4) var(--space-3) var(--space-4) 0;
    overflow-y: auto;
  }

  .brand {
    display: flex;
    align-items: center;
    gap: var(--space-3);
    min-height: 48px;
    padding: 0 var(--space-5);
  }

  .app-icon {
    flex: none;
    border-radius: 6px;
  }

  h1 {
    font-size: 20px;
    font-weight: 600;
    line-height: 1.3;
  }

  .sidebar ul {
    display: grid;
    gap: 2px;
  }

  .sidebar-extra {
    padding-top: var(--space-2);
    border-top: 1px solid var(--hairline);
  }

  .sidebar a,
  .sidebar button {
    display: flex;
    align-items: center;
    gap: var(--space-4);
    width: 100%;
    min-height: 40px;
    padding: 0 var(--space-5);
    border: 0;
    border-radius: 0 999px 999px 0;
    background: none;
    color: var(--text);
    font-size: 14px;
    text-align: left;
    text-decoration: none;
  }

  .sidebar a:hover,
  .sidebar button:hover {
    background: var(--surface-muted);
  }

  .sidebar a[aria-current='page'] {
    background: color-mix(in srgb, var(--accent) 14%, var(--surface));
    color: var(--accent-strong);
    font-weight: 600;
  }

  .sidebar button > :global(.line-icon:last-child) {
    color: var(--muted);
  }

  .grow {
    flex: 1;
  }

  .content {
    justify-self: center;
    display: grid;
    align-content: start;
    gap: var(--space-5);
    width: 100%;
    max-width: 720px;
    padding: var(--space-5) var(--space-5) var(--space-6);
  }

  .prompt {
    display: flex;
    align-items: center;
    gap: var(--space-4);
    min-height: calc(36px + 2 * var(--space-4));
    padding: var(--space-4);
    border-radius: var(--radius-md);
    background: var(--surface);
    box-shadow:
      0 1px 2px rgb(15 23 32 / 0.12),
      0 1px 3px 1px rgb(15 23 32 / 0.06);
  }

  .prompt > :global(.line-icon) {
    color: var(--accent);
  }

  .prompt-text {
    display: grid;
    flex: 1;
    gap: 2px;
  }

  .prompt-title {
    font-size: 14px;
  }

  .prompt .button {
    min-height: 36px;
    padding-block: 0;
    text-decoration: none;
  }

  .about a.button {
    gap: 4px;
    text-decoration: none;
  }

  .about a[target='_blank']::after {
    display: inline-block;
    width: 12px;
    height: 12px;
    margin-left: 3px;
    vertical-align: -1px;
    background: currentColor;
    content: '';
    mask: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='black' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpath d='M14 4h6v6M20 4l-9 9M18 14v5a1 1 0 0 1-1 1H5a1 1 0 0 1-1-1V7a1 1 0 0 1 1-1h5'/%3E%3C/svg%3E")
      center / contain no-repeat;
  }

  .pane {
    display: grid;
    gap: var(--space-6);
  }

  .pane[hidden] {
    display: none;
  }

  section {
    display: grid;
    gap: var(--space-3);
    scroll-margin-top: var(--space-5);
  }

  .section-head {
    display: grid;
    gap: 2px;
  }

  .section-head.with-action {
    grid-template-columns: minmax(0, 1fr) auto;
    align-items: center;
    margin-block: -6px;
  }

  h2 {
    display: flex;
    align-items: center;
    gap: var(--space-2);
    font-size: 15px;
    font-weight: 500;
    line-height: 1.4;
  }

  h2 > :global(.line-icon) {
    color: var(--muted);
  }

  .group.shortcuts > * + * {
    border-top: 0;
  }

  .group.padded {
    gap: 0;
  }

  .group.padded > * + * {
    border-top: 0;
  }

  .sites {
    width: 100%;
    border-collapse: collapse;
  }

  .sites th,
  .sites td {
    padding: 6px 8px 6px 0;
    text-align: left;
    vertical-align: middle;
  }

  .sites thead th {
    color: var(--muted);
    font-size: 11.5px;
    font-weight: 600;
  }

  .sites .site-host {
    font-weight: 600;
    overflow-wrap: anywhere;
  }

  .sites select,
  .site-language :global(select) {
    width: 100%;
    min-width: 0;
    padding: 6px 8px;
    border: 1px solid var(--border);
    border-radius: var(--radius-sm);
    background: var(--surface);
    color: var(--text);
  }

  .site-language :global(.field > span) {
    position: absolute;
    width: 1px;
    height: 1px;
    overflow: hidden;
    clip: rect(0 0 0 0);
  }

  .add-site {
    display: grid;
    grid-template-columns: minmax(0, 320px) auto;
    justify-content: start;
    gap: var(--space-2);
  }

  .add-site input {
    width: auto;
    height: 36px;
    padding: 0 9px;
    border: 1px solid var(--border);
    border-radius: var(--radius-sm);
    background: var(--surface);
    color: var(--text);
  }

  .load-error {
    display: flex;
    align-items: center;
    gap: var(--space-3);
  }

  .visually-hidden {
    position: absolute;
    width: 1px;
    height: 1px;
    overflow: hidden;
    clip: rect(0 0 0 0);
  }

  .cache-row {
    border-top: 1px solid var(--hairline) !important;
  }

  .engine-rows {
    display: grid;
    border-top: 1px solid var(--hairline);
  }

  .engine-rows .setting + .setting {
    border-top: 1px solid var(--hairline);
  }

  .diag-fold {
    padding: var(--space-4) 0;
    border-top: 1px solid var(--hairline) !important;
  }

  .diag-fold > summary {
    font-size: 14px;
  }

  .diag {
    display: grid;
    gap: var(--space-2);
    margin: var(--space-3) 0;
  }

  .diag div {
    display: flex;
    justify-content: space-between;
    gap: var(--space-3);
  }

  .diag dt {
    color: var(--muted);
  }

  .diag dd {
    margin: 0;
    text-align: right;
    font-variant-numeric: tabular-nums;
  }

  .diag .runtime {
    white-space: pre-line;
  }

  .about p {
    white-space: pre-line;
  }

  h4 {
    margin: 0 0 var(--space-1);
    font-size: 13px;
  }

  .terms {
    display: grid;
    gap: var(--space-3);
    margin-top: var(--space-2);
  }

  .terms .conditions {
    display: grid;
    gap: var(--space-1);
    margin-top: var(--space-2);
    padding-left: 18px;
    list-style: disc;
  }

  .more-info .links {
    display: grid;
    gap: var(--space-1);
    margin-top: var(--space-2);
    padding-left: 18px;
    list-style: disc;
  }

  .links {
    display: flex;
    flex-wrap: wrap;
    gap: var(--space-1) var(--space-4);
  }

  .footer {
    display: grid;
    gap: var(--space-1);
  }

  @media (max-width: 860px) {
    .page {
      grid-template-columns: minmax(0, 1fr);
    }

    .sidebar {
      position: static;
      height: auto;
      padding-right: 0;
    }

    .sidebar ul {
      display: flex;
      flex-wrap: wrap;
    }

    .sidebar a,
    .sidebar button {
      width: auto;
      border-radius: 999px;
    }
  }
</style>
