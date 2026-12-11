<template>
  <n-form-item :label="label" :required="isRequired" :path="fieldName" :feedback="feedback">
    <n-date-picker
      v-model:formatted-value="fieldValue"
      :id="fieldName"
      :placeholder="placeholder"
      :clearable="clearable"
      :is-date-disabled="dateDisabled"
      :disabled="!isEditable"
      type="date"
      value-format="yyyy-MM-dd"
      :actions="['clear']"
    />
  </n-form-item>
</template>

<script setup>
import { computed, inject } from 'vue';
import { useStore } from 'vuex';

const props = defineProps({
  modelValue: String,
  fieldName: String,
  required: {
    type: Boolean,
    default: false,
  },
  clearable: {
    type: Boolean,
    default: false,
  },
  help: {
    type: String,
    default: null,
  },
  placeholder: {
    type: String,
    default: null,
  },
  min: {
    type: String,
    default: null,
  },
  max: {
    type: String,
    default: null,
  },
});

const emit = defineEmits(['update:modelValue']);

const store = useStore();
const fields = computed(() => store.getters.fields);
const editMode = computed(() => store.getters.editMode);

const field = computed(() => fields.value[props.fieldName]);
const isRequired = computed(
  () =>
    props.required ||
    ('validation_rules' in field.value && Object.values(field.value.validation_rules).includes('required')),
);
const isEditable = computed(() => !editMode.value || field.value.editable !== false);
const label = computed(() => field.value.label);

const formErrors = inject('formErrors');
const hasError = computed(() => props.fieldName in formErrors.value);
const error = computed(() => (hasError.value ? formErrors.value[props.fieldName] : ''));
const feedback = computed(() => (hasError.value ? error.value : props.help));

function boundToDate(bound, fallback) {
  if (bound === 'now') {
    return new Date();
  }
  if (bound === null) {
    return new Date(fallback);
  }
  return new Date(bound + 'T00:00:00.000');
}

function dateDisabled(ts) {
  const minDate = boundToDate(props.min, '0001-01-01T00:00:00.000');
  const maxDate = boundToDate(props.max, '2999-12-31T00:00:00.000');
  return ts < minDate.getTime() || ts > maxDate.getTime();
}

const fieldValue = computed({
  get() {
    return props.modelValue === '' ? null : props.modelValue;
  },
  set(value) {
    if (value && dateDisabled(new Date(value + 'T00:00:00.000').getTime())) {
      return;
    }
    emit('update:modelValue', value);
  },
});
</script>
