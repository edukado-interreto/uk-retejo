<script setup>
import { ref, watch } from 'vue';
import { NCollapse, NCollapseItem, NConfigProvider } from 'naive-ui';
import { IconReceiptEuro, IconBan, IconCircleCheck } from '@tabler/icons-vue';
import { useKotizoj, useMediaQuery } from './useKotizoj';
import PersonaBox from './PersonaBox.vue';
import PriceTable from './PriceTable.vue';
import PeriodCards from './PeriodCards.vue';
import EligibilityCards from './EligibilityCards.vue';
import RegistrationTimeline from './RegistrationTimeline.vue';
import './kotizoj.css';

const props = defineProps({
  /** Datumoj de la kongreso, konstruitaj el la datumoj de la aliĝilo (vidu src/pages/PriceTable.vue). */
  data: { type: Object, required: true },
  /** Indekso de la nuna aliĝperiodo, kalkulita de la servilo. */
  currentPeriod: { type: Number, default: null },
  /** Oficiala nomo de la lando rekonita ĉe la servilo, aŭ null. */
  detectedCountry: { type: String, default: null },
});

const country = ref(props.detectedCountry);
watch(
  () => props.detectedCountry,
  (v) => {
    if (v && !country.value) country.value = v;
  },
);

const { periods, nowIndex, category, countryOptions, texts, price } = useKotizoj(
  () => props.data,
  () => props.currentPeriod,
  country,
);
const isMobile = useMediaQuery('(max-width: 767px)');

const infoItems = [
  {
    icon: IconReceiptEuro,
    title: 'Kion la kotizo inkluzivas',
    text: 'Partoprenon en la kongresa programo. Ĝi ne inkluzivas loĝadon, manĝojn, ekskursojn, bankedon nek asekuron.',
  },
  {
    icon: IconBan,
    title: 'Repago kaj transdono',
    text: 'La kotizo ne estas repagebla, ankaŭ se vi ne povas partopreni, kaj kongresaneco ne estas transdonebla al alia persono.',
  },
  {
    icon: IconCircleCheck,
    title: 'Kompleta aliĝo',
    text: 'UEA traktas aliĝon nur post ricevo de la aliĝilo kaj kompleta pago. Pagmanieroj estas indikitaj en la aliĝilo.',
  },
];

const themeOverrides = {
  common: {
    primaryColor: '#006045',
    primaryColorHover: '#007a55',
    primaryColorPressed: '#004230',
    primaryColorSuppl: '#007a55',
    fontFamily: 'inherit',
    borderRadius: '12px',
  },
};
</script>

<template>
  <n-config-provider :theme-overrides="themeOverrides" abstract>
    <div class="kt-page">
      <p class="kt-lead">
        Ju pli frue vi aliĝas kaj pagas, des malpli vi pagas. La aliĝilo aŭtomate kalkulas vian kotizon.
      </p>

      <PersonaBox
        v-model:country="country"
        :category="category"
        :period="periods[nowIndex]"
        :is-last="nowIndex === periods.length - 1"
        :options="countryOptions"
        :aligxilo-url="data.aligxiloUrl"
      />

      <section class="kt-section kt-section--prices" aria-labelledby="kt-h-kotizoj">
        <h2 id="kt-h-kotizoj" class="kt-h2">Kotizoj laŭ aliĝperiodo</h2>
        <PeriodCards
          v-if="isMobile"
          :periods="periods"
          :now-index="nowIndex"
          :category="category"
          :texts="texts"
          :price="price"
        />
        <PriceTable
          v-else
          :periods="periods"
          :now-index="nowIndex"
          :category="category"
          :texts="texts"
          :price="price"
        />

        <div class="kt-notes">
          <!-- La regulo pri la dato de pago estas ĉiam videbla, ĉar ĝi influas la prezon. -->
          <p>Por la aliĝperiodo decidas la dato, kiam via pago alvenas al CO aŭ al peranto, ne la dato de la aliĝilo.</p>

          <!-- Ĉe telefono la ceteraj klarigoj estas en faldebla bloko. -->
          <component :is="isMobile ? NCollapse : 'div'">
            <component
              :is="isMobile ? NCollapseItem : 'div'"
              v-bind="isMobile ? { title: 'Klarigoj al la tabelo', name: 'klarigoj' } : { class: 'kt-notes' }"
            >
              <p>
                A kaj B estas landokategorioj. Emfazita estas la kolumno de via lando.
                <a href="#kt-landoj">Ĉiuj landoj</a>
              </p>
              <p>
                Membro de UEA signifas individuan membron de UEA (dumvivan, bazan aŭ abonantan) en la momento de aliĝo.
                Membroj nur de landa asocio (aligitaj membroj) pagas kiel nemembroj. Se vi volas membriĝi, vi povas fari
                tion rekte en la aliĝilo.
              </p>
            </component>
          </component>
        </div>
      </section>

      <EligibilityCards :junulo="data.junulo" :senpage-post="data.senpage_post" />

      <section class="kt-section" aria-labelledby="kt-h-pliaj">
        <h2 id="kt-h-pliaj" class="kt-h2">Pliaj informoj</h2>
        <RegistrationTimeline />
        <div class="kt-grid kt-grid--3 kt-info">
          <div v-for="it in infoItems" :key="it.title" class="kt-info__item">
            <div class="kt-cardbox__head">
              <component :is="it.icon" :size="26" :stroke-width="1.8" aria-hidden="true" />
              <h3>{{ it.title }}</h3>
            </div>
            <p>{{ it.text }}</p>
          </div>
        </div>
      </section>

      <section id="kt-landoj" class="kt-section" aria-labelledby="kt-h-landoj">
        <h2 id="kt-h-landoj" class="kt-h2">Landokategorioj</h2>
        <p class="kt-text">
          Via lando estas la lando, en kiu vi loĝas la plej grandan parton de la jaro, ne nepre via ŝtataneco.
        </p>
        <n-collapse class="kt-lists">
          <n-collapse-item title="A-landoj" name="A">
            <p class="kt-text">{{ data.landoj_A.join(', ') }}.</p>
          </n-collapse-item>
          <n-collapse-item title="B-landoj (ĉiuj ceteraj)" name="B">
            <p class="kt-text">{{ data.landoj_B.join(', ') }}.</p>
          </n-collapse-item>
        </n-collapse>
      </section>

      <p class="kt-contact">Demandoj? Skribu al <a href="mailto:kongresoj@co.uea.org">kongresoj@co.uea.org</a>.</p>
    </div>
  </n-config-provider>
</template>
