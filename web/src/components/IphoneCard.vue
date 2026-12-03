<script setup lang="ts">
import QRCode from 'qrcode';
import { onMounted, ref, watch } from 'vue';
import { useI18n } from 'vue-i18n';
import { api, getToken, post } from '../api.ts';
import { notifyError } from '../store.ts';

/** Links the iPhone through Tailscale and pairs it with a QR code (URL + pairing token). */
defineProps<{ local: boolean; aiOk: boolean }>();
const { t } = useI18n();
const r = ref<{ installed: boolean; serving: boolean; url: string | null } | null>(null);
const busy = ref(false);
const qr = ref<string | null>(null);
/** Tailscale's approval page when Serve/HTTPS is not yet enabled on the tailnet. */
const consent = ref<string | null>(null);

const load = () => api<typeof r.value>('/api/remote').then((v) => (r.value = v)).catch(notifyError);
onMounted(load);


/** Tailscale's iOS app on the App Store. */
const TAILSCALE_IOS = 'https://apps.apple.com/app/tailscale/id1470499037';
const toQr = (text: string) => QRCode.toDataURL(text, { margin: 1, width: 220, color: { dark: '#0D0E11', light: '#EDEBE5' } });

watch(r, async (v) => {
  qr.value = null;
  if (!v) return;
  if (!v.installed) qr.value = await toQr(TAILSCALE_IOS);
  // The PWA reads #pair=<token> on first load and pairs itself.
  else if (v.serving && v.url) qr.value = await toQr(`${v.url}/#pair=${getToken() ?? ''}`);
});

async function enable() {
  busy.value = true;
  try {
    const res = await post<{ url: string | null; consentUrl?: string | null }>('/api/remote/enable');
    consent.value = res.consentUrl ?? null;
    await load();
  } catch (e) {
    notifyError(e);
  } finally {
    busy.value = false;
  }
}
</script>

<template>
  <section class="card" aria-labelledby="a-iphone">
    <h2 id="a-iphone">{{ t('iphone.title') }}</h2>
    <p v-if="!r" class="muted">{{ t('common.loading') }}</p>
    <template v-else-if="!r.installed">
      <span class="status ko"><span class="dot" aria-hidden="true" /> {{ t('iphone.noTailscale') }}</span>
      <p class="muted" style="margin: 0; font-size: 13px; line-height: 1.6">{{ t('iphone.installTailscale') }}</p>
      <div v-if="qr" style="display: flex; flex-wrap: wrap; gap: 16px; align-items: center">
        <img :src="qr" width="160" height="160" :alt="t('iphone.tailscaleQrAlt')" style="border-radius: 12px" />
        <p class="muted" style="flex: 1 1 180px; margin: 0; font-size: 13px; line-height: 1.6">{{ t('iphone.tailscaleScan') }}</p>
      </div>
      <a class="btn" href="https://tailscale.com/download" target="_blank" rel="noopener noreferrer" style="align-self: flex-start">tailscale.com/download</a>
      <button type="button" class="btn" style="align-self: flex-start" @click="load">{{ t('setup.recheck') }}</button>
    </template>
    <template v-else-if="!r.serving && consent">
      <span class="status ko"><span class="dot" aria-hidden="true" /> {{ t('iphone.consentTitle') }}</span>
      <p class="muted" style="margin: 0; font-size: 13px; line-height: 1.6">{{ t('iphone.consentNote') }}</p>
      <a class="btn btn-prim" :href="consent" target="_blank" rel="noopener noreferrer" style="align-self: flex-start">{{ t('iphone.consentOpen') }}</a>
      <button type="button" class="btn" :disabled="busy" style="align-self: flex-start" @click="enable">{{ busy ? t('common.loading') : t('iphone.consentRetry') }}</button>
    </template>
    <template v-else-if="!r.serving">
      <span class="status ko"><span class="dot" aria-hidden="true" /> {{ t('iphone.notShared') }}</span>
      <p class="muted" style="margin: 0; font-size: 13px; line-height: 1.6">{{ t('iphone.shareNote') }}</p>
      <button v-if="local" type="button" class="btn btn-prim" :disabled="busy" style="align-self: flex-start" @click="enable">{{ busy ? t('common.loading') : t('iphone.share') }}</button>
      <p v-else class="muted" style="font-size: 13px">{{ t('setup.google.onlyLocal') }}</p>
    </template>
    <template v-else>
      <span class="status ok"><span class="dot" aria-hidden="true" /> {{ t('iphone.ready') }}</span>
      <div style="display: flex; flex-wrap: wrap; gap: 16px; align-items: center">
        <img v-if="qr" :src="qr" width="160" height="160" :alt="t('iphone.qrAlt')" style="border-radius: 12px" />
        <ol class="howto" style="flex: 1 1 180px">
          <li>{{ t('iphone.step1') }}</li>
          <li>{{ t('iphone.step2') }}</li>
          <li>{{ t('iphone.step3') }}</li>
        </ol>
      </div>
      <span class="mono muted" style="font-size: 12px; overflow-wrap: anywhere">{{ r.url }}</span>
      <p class="muted" style="margin: 0; font-size: 12px; line-height: 1.5">{{ t('iphone.askNote') }}</p>
    </template>
    <span :class="['status', aiOk ? 'ok' : 'ko']" style="margin-top: auto; font-size: 13px">
      <span class="dot" aria-hidden="true" /> {{ aiOk ? t('iphone.aiOk') : t('iphone.aiKo') }}
    </span>
  </section>
</template>
