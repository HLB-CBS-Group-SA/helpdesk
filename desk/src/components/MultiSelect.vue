<template>
  <!-- HLB-FORK: multi-select — a field the submitter can tick several answers
       on. Upstream's intake form has no such control: `url_method` renders a
       single-choice Combobox, and a Select holds one value. Onboarding needs
       both (a joiner goes on several distribution lists and needs a laptop AND a
       monitor), and making them free text would lose the live M365 list.

       Built AROUND frappe-ui's Combobox rather than replacing it, so the
       search, filtering and keyboard handling stay frappe-ui's and keep working
       after a rebase. This adds only "append on pick" and "chips you can remove".
       Same v-model contract as the controls UniInput and TicketField render
       (model-value in, update:modelValue out). Upstream's own MultiSelect.vue at
       this path is unused upstream and is replaced.
       See customisations.manifest.json id=ui-multi-select. -->
  <div class="w-full space-y-1.5">
    <!-- HLB-FORK: multi-select — read-only (a set-only-once field after
         submission, app #119): the chips without the picker or the ✕. -->
    <Combobox
      v-if="!readonly && !disabled"
      trigger="button"
      size="sm"
      :options="available"
      :model-value="null"
      :placeholder="placeholder"
      @update:model-value="add"
    />
    <div v-if="selected.length" class="flex flex-wrap gap-1.5">
      <component
        :is="locked ? 'span' : 'button'"
        v-for="value in selected"
        :key="value"
        :type="locked ? undefined : 'button'"
        class="flex max-w-full items-center gap-1 rounded-4 bg-surface-gray-2 px-2 py-1 text-left text-p-sm text-ink-gray-7"
        :class="!locked && 'hover:bg-surface-gray-3'"
        @click="!locked && remove(value)"
      >
        <!-- HLB-FORK: multi-select — a long "Name <address>" wraps inside its
             chip, left-aligned, instead of centring and overflowing the field. -->
        <span class="min-w-0 break-words">{{ labelFor(value) }}</span>
        <LucideX v-if="!locked" class="size-3 shrink-0" aria-hidden="true" />
      </component>
    </div>
  </div>
</template>

<script setup lang="ts">
import { Combobox } from "frappe-ui";
import LucideX from "~icons/lucide/x";
import { computed } from "vue";

interface Option {
  label: string;
  value: string;
}

const props = defineProps<{
  options?: Option[];
  modelValue?: string | null;
  placeholder?: string;
  readonly?: boolean;
  disabled?: boolean;
}>();

const emit = defineEmits<{ (e: "update:modelValue", value: string): void }>();

const locked = computed(() => Boolean(props.readonly || props.disabled));

// Stored as one string so the column stays Small Text — deliberately NOT a
// Select, because frappe's _validate_selects throws on a value outside the
// options list and a multi-select holds several joined together.
//
// NOTE this makes a comma structural: an option VALUE must not contain one.
// Both current users are safe — distribution lists are email addresses and the
// equipment options use colons — but it is a real constraint on new options.
const SEPARATOR = ", ";

const selected = computed<string[]>(() =>
  String(props.modelValue || "")
    .split(",")
    .map((v) => v.trim())
    .filter(Boolean)
);

// Hide what is already picked, so the list cannot produce duplicates.
const available = computed<Option[]>(() =>
  (props.options || []).filter((o) => !selected.value.includes(o.value))
);

function labelFor(value: string): string {
  return (props.options || []).find((o) => o.value === value)?.label || value;
}

// Emits the joined string itself, never { value }: TicketField reads a change
// as `event?.value || event?.target?.value || event`, so removing the LAST chip
// as { value: "" } (falsy) stored the whole object instead of "", and the field
// vanished from the form (app #119).
function commit(values: string[]): void {
  emit("update:modelValue", values.join(SEPARATOR));
}

function add(option: Option | string | null | undefined): void {
  const value = typeof option === "string" ? option : option?.value;
  if (!value || selected.value.includes(value)) return;
  commit([...selected.value, value]);
}

function remove(value: string): void {
  commit(selected.value.filter((v) => v !== value));
}
</script>
