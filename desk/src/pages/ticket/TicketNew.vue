<template>
  <div class="flex flex-col overflow-y-auto">
    <LayoutHeader>
      <template #left-header>
        <Breadcrumbs :items="breadcrumbs" />
      </template>
      <template #right-header>
        <CustomActions
          v-if="template.data?._customActions"
          :actions="template.data?._customActions"
        />
      </template>
    </LayoutHeader>
    <!-- Container -->
    <div
      class="flex flex-col gap-5 py-6 h-full flex-1 self-center overflow-auto mx-auto w-full max-w-4xl px-5"
    >
      <!-- custom fields descriptions -->
      <div v-if="Boolean(template.data?.about)" class="">
        <div class="prose-f" v-html="sanitize(template.data.about)" />
      </div>
      <!-- custom fields -->
      <!-- HLB-FORK: multi-select — a pick-several field takes the whole row;
           row-dense lets the next short field fill the gap it leaves. -->
      <div
        class="grid grid-cols-1 gap-4 sm:grid-cols-3 grid-flow-row-dense"
        v-if="Boolean(visibleFields)"
      >
        <UniInput
          v-for="field in genericFields"
          :key="field.fieldname"
          :class="field.hlb_multiple && 'sm:col-span-3'"
          :field="field"
          :value="templateFields[field.fieldname]"
          @change="
            (e) => handleOnFieldChange(e, field.fieldname, field.fieldtype)
          "
        >
          <template v-if="field.fieldname === 'priority'" #label-extra>
            <template
              v-if="
                ticketPriorityResource.dataMap[templateFields[field.fieldname]]
                  ?.description
              "
            >
              <Tooltip
                :text="
                  ticketPriorityResource.dataMap[
                    templateFields[field.fieldname]
                  ].description.trim()
                "
              >
                <lucide-circle-question-mark class="h-4 w-4 text-ink-gray-6" />
              </Tooltip>
            </template>
          </template>
        </UniInput>
      </div>
      <!-- HLB-FORK: type-notice — show the selected HD Ticket Type's own
           `description` as a visible notice. Upstream has no per-type guidance
           anywhere on the intake form: `HD Ticket Template.about` is per
           TEMPLATE so it shows the same words for every type.
           Picking the wrong ticket type is our most common intake mistake and
           it mis-routes the ticket, so the guidance has to react to the choice.
           Deliberately a notice and not a Tooltip like the priority one beside
           it: somebody choosing the wrong type does not know they have anything
           to hover over. See customisations.manifest.json id=ui-type-notice. -->
      <div
        v-if="ticketTypeNotice"
        class="rounded-4 border border-outline-gray-2 bg-surface-gray-1 px-3 py-2 text-p-sm text-ink-gray-6"
      >
        {{ ticketTypeNotice }}
      </div>
      <!-- HLB-FORK: procurement-form — the expenditure requisition draws its
           own pr_* fields, laid out as the paper form. -->
      <ProcurementForm
        v-if="isProcurement"
        v-model:files="procurementFiles"
        :doc="requestValues"
        :fields="procurementFields"
        @update:subject="(line) => (subject = line)"
      />
      <!-- HLB-FORK: request-form — any other type with its own form (HR
           Onboarding / Offboarding) is drawn from its DocType. -->
      <TicketRequestForm
        v-else-if="requestForm.data?.fields?.length"
        :fields="requestForm.data.fields"
        :values="requestValues"
        :context="templateFields"
        @change="(e) => (requestValues[e.fieldname] = e.value)"
      />
      <!-- existing fields -->
      <div
        class="flex flex-col"
        :class="(subject.length >= 2 || description.length) && 'gap-5'"
      >
        <div class="flex flex-col gap-2">
          <!-- HLB-FORK: subject-per-type — the label and placeholder come from
               subjectCopy instead of being hardcoded, so a ticket type can
               repurpose Subject. See the comment on SUBJECT_OVERRIDES below. -->
          <span class="block text-sm text-ink-gray-6">
            {{ subjectCopy.label }}
            <span class="place-self-center text-ink-red-5"> * </span>
          </span>
          <!-- TextInput rings only on :focus-visible, so a click leaves the
               field with no outline; class lands on its wrapper, not the input -->
          <!-- HLB-FORK: procurement-form — a Procurement Request's subject
               is made from its form (#92), so it is shown, not typed. -->
          <TextInput
            v-model="subject"
            variant="outline"
            :placeholder="subjectCopy.placeholder"
            :disabled="isProcurement"
            maxlength="140"
          />
        </div>
        <!-- HLB-FORK: request-spec — what to write, directly above where they
             write it. See the comment on requestSpec below.

             Not in a bordered box: the type notice above is already a box, and
             two stacked boxes read as chrome rather than as the one thing on
             the form somebody actually has to act on. Colour carries it
             instead, and the extra top margin keeps it off the field above. -->
        <div v-if="requestSpec.length" class="mt-0.5 flex flex-col gap-2">
          <span class="block text-sm text-ink-gray-7">
            {{ __("Request Specification") }}
          </span>
          <div class="text-p-sm text-ink-blue-5">
            <p>
              {{
                __(
                  "The following information should be provided below without which the request cannot be initiated."
                )
              }}
            </p>
            <ol
              v-if="requestSpec.length > 1"
              class="mt-1.5 list-decimal ps-5 italic"
            >
              <li v-for="(item, index) in requestSpec" :key="index">
                {{ item }}
              </li>
            </ol>
            <!-- A single requirement is a sentence, not a list of one. -->
            <p v-else class="mt-1.5 italic">{{ requestSpec[0] }}</p>
          </div>
        </div>
        <SearchArticles
          v-if="isCustomerPortal"
          :query="subject"
          class="shadow-sm"
        />
        <div v-if="isCustomerPortal">
          <!-- HLB-FORK: additional-requirements -->
          <AdditionalRequirements
            v-if="asksAdditional"
            class="mb-5"
            :model-value="additional"
            @update:model-value="setAdditional"
          />
          <h4
            v-show="subject.length <= 2 && description.length === 0"
            class="text-p-sm text-ink-gray-4 ms-1"
          >
            {{ __("Please enter a subject to continue") }}
          </h4>
          <TicketTextEditor
            v-show="subject.length > 2 || description.length > 0"
            ref="editor"
            v-model:attachments="attachments"
            v-model:content="description"
            :placeholder="editorHint"
            expand
            :uploadFunction="
              (file: any, options: any) =>
                track(uploadFunction(file, null, null, true, options))
            "
          >
            <template #bottom-right>
              <!-- A disabled button fires no pointer events, so the span
                   carries the hover for the tooltip -->
              <Tooltip
                :text="isUploading ? __('Please wait, media is uploading') : ''"
              >
                <span class="inline-flex">
                  <Button
                    :label="__('Submit')"
                    theme="gray"
                    variant="solid"
                    :disabled="!canSubmit"
                    @click="() => ticket.submit()"
                  />
                </span>
              </Tooltip>
            </template>
          </TicketTextEditor>
        </div>
      </div>

      <!-- for agent portal -->
      <div v-if="!isCustomerPortal">
        <!-- HLB-FORK: additional-requirements -->
        <AdditionalRequirements
          v-if="asksAdditional"
          class="mb-5"
          :model-value="additional"
          @update:model-value="setAdditional"
        />
        <TicketTextEditor
          ref="editor"
          v-model:attachments="attachments"
          v-model:content="description"
          :placeholder="editorHint"
          expand
          :uploadFunction="
            (file: any, options: any) =>
              track(uploadFunction(file, null, null, true, options))
          "
        >
          <template #bottom-right>
            <Tooltip
              :text="isUploading ? __('Please wait, media is uploading') : ''"
            >
              <span class="inline-flex">
                <Button
                  :label="__('Submit')"
                  theme="gray"
                  variant="solid"
                  :disabled="!canSubmit"
                  @click="() => ticket.submit()"
                />
              </span>
            </Tooltip>
          </template>
        </TicketTextEditor>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { LayoutHeader, UniInput } from "@/components";
import {
  handleLinkFieldUpdate,
  handleSelectFieldUpdate,
  parseField,
  setupCustomizations,
} from "@/composables/formCustomisation";
// HLB-FORK: type-change-warning
import {
  answersOf,
  confirmTypeChange,
} from "@/composables/useTypeChangeWarning";
import { useAuthStore } from "@/stores/auth";
import { globalStore } from "@/stores/globalStore";
import { capture } from "@/telemetry";
import { __ } from "@/translation";
import { Field } from "@/types";
import { useUploadTracker } from "@/composables/useUploadTracker";
import { isContentEmpty, isCustomerPortal, uploadFunction } from "@/utils";
import { useOnboarding } from "@framework/ui";
import {
  Breadcrumbs,
  Button,
  call,
  createListResource,
  createResource,
  TextInput,
  usePageMeta,
} from "frappe-ui";
import sanitizeHtml from "sanitize-html";
import {
  computed,
  defineAsyncComponent,
  onMounted,
  reactive,
  ref,
  watch,
} from "vue";
import { useRoute, useRouter } from "vue-router";
import SearchArticles from "../../components/SearchArticles.vue";
// HLB-FORK: additional-requirements
import AdditionalRequirements from "../../components/ticket/AdditionalRequirements.vue";
import ProcurementForm from "../../components/ticket/ProcurementForm.vue";
// HLB-FORK: request-form
import TicketRequestForm from "../../components/ticket/TicketRequestForm.vue";
import {
  missingRequired,
  requestSections,
} from "@/composables/useTicketRequest";
const TicketTextEditor = defineAsyncComponent(
  () => import("./TicketTextEditor.vue")
);

interface P {
  templateId?: string;
}

const props = withDefaults(defineProps<P>(), {
  templateId: "",
});

const route = useRoute();
const router = useRouter();
const { $dialog } = globalStore();
const { updateOnboardingStep } = useOnboarding("helpdesk") ?? {};
const { isManager, userId: userID } = useAuthStore();
// Pre-filled by the command palette's "Create ticket …" fallback.
const { isUploading, track } = useUploadTracker();
// Read off the content model, not the editor ref: the ref is empty on the first
// render, which let the button paint enabled before flipping to disabled
// HLB-FORK: optional-body, editor-hint — the body is needed only where
// bodyRequired says so, and a type's untouched starting body counts as none.
const canSubmit = computed(
  () =>
    Boolean(subject.value) &&
    (!bodyRequired.value ||
      (!isContentEmpty(description.value) && !bodyUntouched.value)) &&
    !ticket.loading &&
    !isUploading.value
);

const subject = ref(String(route.query.subject ?? ""));
const description = ref("");
const attachments = ref([]);
const templateFields = reactive({});

// HLB-FORK: procurement-form — the Procurement Request is the expenditure
// requisition form (company_helpdesk #52). Its fields (all named pr_*) are
// drawn by ProcurementForm, in the paper form's sections and with its input
// behaviour (amount and phone masks, text areas, live VAT, uploads), rather
// than one by one in the generic grid. Validation is unchanged: they are still
// template fields, so a required one that is showing still blocks Submit.
// Section E is its own field there, so the body is optional for this type.
// See customisations.manifest.json id=ui-procurement-form.
const PROCUREMENT_TYPE = "Procurement Request";
const isProcurement = computed(
  () =>
    (templateFields as Record<string, string>)["ticket_type"] ===
    PROCUREMENT_TYPE
);
const procurementFiles = ref([]);

// HLB-FORK: request-form — a ticket type with its own form keeps it in its own
// DocType (company_helpdesk hd_ticket/requests.py, owner 2026-10-22). Its
// fields come from the server for the chosen type; its answers are kept apart
// from the ticket's and sent with it as `hlb_request`.
const requestValues = reactive<Record<string, any>>({});
const requestForm = createResource({
  url: "company_helpdesk.api.request_form",
  method: "GET",
});
watch(
  () => (templateFields as Record<string, string>)["ticket_type"],
  (ticketType) => {
    for (const key of Object.keys(requestValues)) delete requestValues[key];
    if (ticketType) requestForm.fetch({ ticket_type: ticketType });
    else requestForm.data = null;
  }
);
// ProcurementForm draws its own layout from these fields (sections A to G).
const procurementFields = computed(() =>
  requestSections(requestForm.data?.fields || [], requestValues, false).flatMap(
    (section) => section.fields
  )
);

// HLB-FORK: subject-per-type — let a ticket type rename Subject.
//
// WHY: there is exactly ONE new-ticket form for every ticket type (template
// "Default", with per-type fields shown via depends_on), and Subject's label and
// placeholder were hardcoded here. Software Requests needed Subject to BE the
// software name — so the request is readable in the ticket list — without a
// second "Software / tool name" field duplicating it, and without renaming
// Subject for Operational Incidents, HR Onboarding and the rest.
//
// Keyed on the HD Ticket Type name, so adding a type here is a one-line change.
// Anything not listed keeps the upstream wording untouched.
//
// Strings are stored raw and passed through __() at read time, not at module
// load, so translations resolve after the locale is ready.
// HLB-FORK: editor-hint — per-SUB-TYPE placeholder for the body editor.
// Retiring narrative custom fields ("Alternatives considered", "What do you need
// added or changed?") moved that prose into the body, so the body has to ask for
// it. Upstream's placeholder is the single word-pair "Detailed explanation" for
// every ticket in the system.
//
// Keyed on the sub-type VALUE rather than on (type, field): those values are
// already unique across the whole form — they are what the SLA conditions and
// the routing table match on — so a flat map needs no second lookup and stays
// readable as more sub-types arrive.
// See customisations.manifest.json id=ui-editor-hint.
const EDITOR_HINTS: Record<string, string> = {
  "New software request":
    "Please provide as much detail as possible and upload the business case below.",
  Onboarding:
    // Job title and cell phone are form fields again (app #119).
    "Please include: certifications (e.g. CA(SA), RA, CISA), and any special requests.",
  Offboarding: "Provide specific instructions e.g. Email forwarding address.",
};

// HLB-FORK: editor-hint — the same idea one level up. Operational Incident,
// Security Incident and Project & Innovation want ONE prompt for the whole type
// rather than a different one per sub-type, and each has just retired several
// narrative fields into the body, so the body has to ask for what they held.
const TYPE_EDITOR_HINTS: Record<string, string> = {
  "Operational Incident":
    "Please describe the issue in detail, including what you were busy with at the time and what you saw on screen. Paste or attach screenshots and any supporting documentation.",
  "Security Incident":
    "Please supply as much detail as possible, including but not limited to what preceded the incident and what has already been done in response to it.",
  // HLB-FORK: procurement-form — the form carries the request; the body is extra.
  "Procurement Request":
    "Anything else Practice Management should know (optional).",
  "Project & Innovation Request":
    "Please describe the problem or opportunity, how this is done today, the outcome you want and how you would measure success, the systems and data involved, the expected benefit, and any indicative budget.",
};

// HLB-FORK: request-spec — the sub-type lives in a different Custom Field per
// ticket type. Read ONLY the one that belongs to the type currently selected:
// a sub-type picked under a previous type stays in templateFields when the type
// changes, and scanning every field let it keep driving the spec, the editor
// hint and the optional body after the switch (#61 — "change the ticket type
// and it doesn't always update"). Same map as company_helpdesk
// setup/routing.py SUBTYPE_FIELD.
const SUBTYPE_FIELD_OF_TYPE: Record<string, string> = {
  "Service Request": "sr_category",
  "Operational Incident": "oi_category",
  "Security Incident": "si_category",
  "Software Request": "swr_category",
  "Project & Innovation Request": "pi_category",
  "GITC & IT Audit Request": "au_support_type",
  "HR Onboarding / Offboarding": "hr_subtype",
  "Confidential Request": "cr_category",
};

const currentSubtype = computed<string>(() => {
  const fields = templateFields as Record<string, string>;
  const field = SUBTYPE_FIELD_OF_TYPE[fields["ticket_type"]];
  return (field && fields[field]) || "";
});

// HLB-FORK: optional-body — sub-types where an empty body is a legitimate
// answer. Upstream disables Submit whenever the editor is empty, which is right
// almost everywhere: a ticket with no description is a ticket somebody has to
// chase. Offboarding is the exception — "remove this person's access on this
// date" is complete once the name and the date are filled in, and forcing a
// sentence there just trains people to type "n/a".
// See customisations.manifest.json id=ui-optional-body.
const OPTIONAL_BODY = new Set(["Offboarding"]);

// HLB-FORK: additional-requirements — the ticket types that ask "Are there
// any additional requirements?" (app #119). No fills the body with a sentence
// that says so; Yes takes that sentence out again if it is still untouched, so
// the requester writes their own. Changing to a type that does not ask clears
// the answer the same way.
// See customisations.manifest.json id=ui-additional-requirements.
const ASKS_ADDITIONAL = new Set(["HR Onboarding / Offboarding"]);
const NO_ADDITIONAL = `<p>${__("No additional requirements")}</p>`;
const additional = ref<"" | "Yes" | "No">("");
const asksAdditional = computed(() =>
  ASKS_ADDITIONAL.has((templateFields as Record<string, string>)["ticket_type"])
);

function setAdditional(answer: "Yes" | "No") {
  additional.value = answer;
  if (answer === "No") description.value = NO_ADDITIONAL;
  else if (description.value === NO_ADDITIONAL) description.value = "";
}

watch(asksAdditional, (asks) => {
  if (asks) return;
  additional.value = "";
  if (description.value === NO_ADDITIONAL) description.value = "";
});

// HLB-FORK: type-change-warning — changing the type after answering the old
// type's questions asks first (owner, 2026-10-19). "Change type" removes those
// answers, so they are not sent with the new type; the server clears them too
// (hd_ticket/types.py clear_other_types). Dismissing keeps the old type.
let revertingType = false;
watch(
  () => (templateFields as Record<string, string>)["ticket_type"],
  (now, before) => {
    if (revertingType) {
      revertingType = false;
      return;
    }
    if (!before || !now || now === before) return;
    const fields = templateFields as Record<string, any>;
    // HLB-FORK: request-form — the type's own form's answers count too.
    const answered = answersOf(before, { ...fields, ...requestValues });
    if (!answered.length) return;
    revertingType = true;
    fields["ticket_type"] = before;
    confirmTypeChange(
      __("The answers you gave for {0} will be removed.", [__(before)]),
      () => {
        answered.forEach((f) => {
          if (f in fields) fields[f] = null;
        });
        fields["ticket_type"] = now;
      }
    );
  }
);

const bodyRequired = computed(
  () => !OPTIONAL_BODY.has(currentSubtype.value) && !isProcurement.value
);

// HLB-FORK: editor-hint — a type's hlb_body_template starts an empty body (#210),
// goes again on a type change while untouched, and alone counts as no body.
const textOf = (html: string) => (html || "").replace(/<[^>]*>/g, "").trim();
const bodyTemplateOf = (type?: string) =>
  (type && ticketTypeResource.dataMap?.[type]?.hlb_body_template) || "";
const bodyUntouched = computed(() => {
  const template = bodyTemplateOf(
    (templateFields as Record<string, string>)["ticket_type"]
  );
  return !!template && textOf(description.value) === textOf(template);
});
watch(
  () => (templateFields as Record<string, string>)["ticket_type"],
  (now, before) => {
    const current = textOf(description.value);
    if (current && current !== textOf(bodyTemplateOf(before))) return;
    description.value = bodyTemplateOf(now);
  }
);

const editorHint = computed(() => {
  const fields = templateFields as Record<string, string>;
  // Sub-type first: it is the more specific answer, so a type-wide prompt never
  // masks one written for a particular sub-type.
  const hint = EDITOR_HINTS[currentSubtype.value];
  if (hint) return __(hint);
  const typeHint = TYPE_EDITOR_HINTS[fields["ticket_type"]];
  if (typeHint) return __(typeHint);
  return __("Detailed explanation");
});

const SUBJECT_OVERRIDES: Record<
  string,
  { label: string; placeholder: string }
> = {
  "Software Request": {
    label: "Software tool name",
    placeholder: "Full software name and version if applicable.",
  },
  "HR Onboarding / Offboarding": {
    label: "Ticket name",
    placeholder: "Filled in from the sub-type and full name.",
  },
  "GITC & IT Audit Request": {
    label: "Client Name",
    placeholder: "The client this audit work is for.",
  },
  // HLB-FORK: procurement-form
  "Procurement Request": {
    label: "Request title",
    placeholder: "Made from the form: payment date, entity, amount.",
  },
};

// HLB-FORK: gitc-year-end — stamp the year end onto the subject on submit.
// An audit queue is read by client AND period: "Acme Ltd" alone is ambiguous
// the moment the next year's work starts, and asking people to type the
// convention by hand produces four spellings of it. Composed at submit rather
// than while typing so the field stays a plain client name to fill in.
const GITC_TICKET_TYPE = "GITC & IT Audit Request";
const SUBJECT_MAX = 140;

function composeSubject(): string {
  const fields = templateFields as Record<string, string>;
  const base = subject.value.trim();
  if (fields["ticket_type"] !== GITC_TICKET_TYPE) return base;
  const yearEnd = (fields["au_year_end"] || "").trim();
  if (!base || !yearEnd) return base;
  const suffix = `YE: ${yearEnd}`;
  // Idempotent: a resubmit after a validation error must not stack suffixes.
  if (base.endsWith(suffix)) return base;
  // HD Ticket.subject is a Data field — varchar(140) — and the input above
  // already lets someone use all 140. Appending would push it over and frappe
  // aborts the insert with CharacterLengthExceededError, so trim the client
  // name rather than lose the period.
  const room = SUBJECT_MAX - suffix.length - 1;
  const head = base.length > room ? base.slice(0, room).trimEnd() : base;
  return `${head} ${suffix}`;
}

// HLB-FORK: hr-ticket-name — derive the subject for HR tickets.
// Every onboarding ticket wants the same subject in the same shape, and asking
// a person to type "Onboarding: Jane Smith" by hand guarantees a list where
// half say "New starter" and half say "onboarding jane". Composing it from the
// two fields that already carry the answer makes the queue sortable and the
// ticket findable by name.
//
// It stays editable rather than read-only: the derived value is right almost
// always, and the rare case that needs something else should not need an agent.
// See customisations.manifest.json id=ui-hr-ticket-name.
const HR_TICKET_TYPE = "HR Onboarding / Offboarding";

watch(
  () => {
    const fields = templateFields as Record<string, string>;
    // HLB-FORK: request-form — the full name is on the HR form.
    return [
      fields["ticket_type"],
      fields["hr_subtype"],
      requestValues["hr_full_name"],
    ];
  },
  ([ticketType, subtype, fullName]) => {
    if (ticketType !== HR_TICKET_TYPE) return;
    const name = (fullName || "").trim();
    if (!subtype || !name) return;
    subject.value = `${subtype}: ${name}`;
  }
);

const subjectCopy = computed(() => {
  const ticketType = (templateFields as Record<string, string>)["ticket_type"];
  const override = SUBJECT_OVERRIDES[ticketType];
  return {
    label: __(override?.label ?? "Subject"),
    placeholder: __(override?.placeholder ?? "A short description"),
  };
});

const template = createResource({
  url: "helpdesk.helpdesk.doctype.hd_ticket_template.api.get_one",
  makeParams: () => ({
    name: props.templateId || "Default",
  }),
  auto: true,
  onSuccess: (data) => {
    description.value = data.description_template || "";
    oldFields = window.structuredClone(data.fields || []);
    setupCustomizations(template, {
      doc: templateFields,
      call,
      router,
      $dialog,
      applyFilters,
    });
    setupTemplateFields(data.fields);
  },
});

function setupTemplateFields(fields) {
  fields.forEach((field: Field) => {
    templateFields[field.fieldname] = "";
  });
}

const ticketPriorityResource = createListResource({
  doctype: "HD Ticket Priority",
  fields: ["name", "description"],
  auto: true,
  cache: "ticketPriorities",
});

// HLB-FORK: type-notice — mirrors ticketPriorityResource above, including the
// dataMap lookup, so the two behave the same way and the portal already proves
// this list is readable to a Website User.
const ticketTypeResource = createListResource({
  doctype: "HD Ticket Type",
  // HLB-FORK: request-spec — hlb_spec is our Custom Field on HD Ticket Type.
  // HLB-FORK: editor-hint — so is hlb_body_template, the body to start with.
  fields: ["name", "description", "hlb_spec", "hlb_body_template"],
  auto: true,
  cache: "ticketTypes",
});

const ticketTypeNotice = computed(() => {
  const selected = (templateFields as Record<string, string>)["ticket_type"];
  if (!selected) return "";
  return ticketTypeResource.dataMap?.[selected]?.description?.trim() || "";
});

// HLB-FORK: request-spec — the numbered list of things a submitter has to put
// in the body before the request can be worked.
//
// The type notice above says which BOX to tick; this says what to WRITE, and
// they are different jobs done at different moments, so it is a second block
// rather than more words in the first one. It sits directly above the editor
// because that is where it has to be readable while typing — a placeholder
// disappears at the first keystroke, which is exactly when the list is needed.
//
// The content lives on the HD Ticket Type record (Custom Field `hlb_spec`, one
// requirement per line), not in a map in this file: the lists differ per type
// and will be rewritten as the SOP settles, and none of that should need a
// fork commit, a tag and a rebuild.
// See customisations.manifest.json id=ui-request-spec.
const requestSpec = computed<string[]>(() => {
  const fields = templateFields as Record<string, string>;
  const selected = fields["ticket_type"];
  if (!selected) return [];
  const raw = ticketTypeResource.dataMap?.[selected]?.hlb_spec || "";
  return raw
    .split("\n")
    .map((line: string) => line.trim())
    .filter((line: string) => line.length > 0);
});

let oldFields = [];

function applyFilters(fieldname: string, filters: any = null) {
  const f: Field = template.data.fields.find((f) => f.fieldname === fieldname);
  if (!f) return;
  if (f.fieldtype === "Select") {
    handleSelectFieldUpdate(f, fieldname, filters, templateFields, oldFields);
  } else if (f.fieldtype === "Link") {
    handleLinkFieldUpdate(f, fieldname, filters, templateFields, oldFields);
  }
}

const customOnChange = computed(() => template.data?._customOnChange);

// HLB-FORK: customer-priority — ticket types where the SUBMITTER picks the
// priority. Priority is hidden from the customer portal everywhere else, via
// HLB-FORK: customer-priority RETIRED 2026-08-30. Priority is no longer on the
// intake template at all — no ticket type asks for it at creation, agents set
// it on the ticket afterwards — so the per-type exception this carried has
// nothing left to except. Removed rather than left inert: an unused branch in
// a forked file is one more thing to re-land on the next rebase for no
// behaviour. See customisations.manifest.json id=ui-customer-priority.
// HLB-FORK: intake-agent-fields — agent-only fields (Visible to: Agents) are the agent's
// workflow on an existing ticket, never asked when raising one, agent or not (app 2026-11-15).
const visibleFields = computed(() => {
  let _fields = template.data?.fields?.filter((f) => f.visible_to !== "Agents");
  if (!_fields) return [];
  return _fields.map((field) => parseField(field, templateFields));
});

// HLB-FORK: procurement-form — the pr_* fields belong to ProcurementForm.
const genericFields = computed(() =>
  visibleFields.value.filter((f) => !f.fieldname.startsWith("pr_"))
);

function handleOnFieldChange(e: any, fieldname: string, fieldtype: string) {
  templateFields[fieldname] = e.value;
  const fieldDependentFns = customOnChange.value?.[fieldname];
  if (fieldDependentFns) {
    fieldDependentFns.forEach((fn: Function) => {
      fn(e.value, fieldtype);
    });
  }
}

const ticket = createResource({
  url: "helpdesk.helpdesk.doctype.hd_ticket.api.new",
  debounce: 300,
  makeParams: () => ({
    doc: {
      description: description.value,
      // HLB-FORK: gitc-year-end
      subject: composeSubject(),
      template: props.templateId,
      ...templateFields,
      // HLB-FORK: request-form — the type's own form, inserted with the ticket.
      ...(requestForm.data?.fields?.length
        ? { hlb_request: { ...requestValues } }
        : {}),
    },
    // HLB-FORK: procurement-form — the quotations and the Director's signed
    // approval are uploaded by the form and attached like any other file.
    attachments: [...attachments.value, ...procurementFiles.value],
  }),
  // HLB-FORK: validate-visible — only demand what the form actually drew.
  //
  // `visibleFields` is the whole template, not the visible part of it: the
  // hiding happens one level down, in UniInput's own
  // `v-if="field.display_via_depends_on"`. Filtering on `required` alone
  // therefore demands fields that are not on screen, and names them in an
  // error the person has no way to act on. On 2026-08-25 a single stray
  // `required: 1` on a Project & Innovation template row blocked submission of
  // EVERY ticket type this way — "Fieldwork completion date is required" on a
  // printer request. The config half is fixed in company_helpdesk; this is the
  // half that made one bad row an outage instead of a stray asterisk.
  //
  // `description` had the same shape of bug: it was unconditional here while
  // the Submit button already honoured `bodyRequired`, so an Offboarding
  // ticket — where optional-body deliberately allows an empty body — offered
  // an enabled button and then refused the submit.
  // See customisations.manifest.json id=ui-validate-visible.
  validate: (params) => {
    const fields =
      visibleFields.value?.filter(
        (f) => f.required && f.display_via_depends_on
      ) || [];
    const toVerify: any[] = [...fields, "subject"];
    if (bodyRequired.value) toVerify.push("description");
    // HLB-FORK: editor-hint — the type's starting text alone is no body.
    if (bodyRequired.value && bodyUntouched.value)
      return __("Description is required");
    for (const field of toVerify) {
      if (!params.doc[field.fieldname || field]) {
        const label = field.label ? __(field.label) : field;
        return `${label} is required`;
      }
    }
    // HLB-FORK: request-form — the type's own form, by its own conditions.
    // The server checks the same again (hd_ticket/request_base.py).
    const missing = missingRequired(requestForm.data?.fields || [], {
      ...templateFields,
      ...requestValues,
    });
    if (missing) return `${__(missing.label)} is required`;
  },
  onSuccess: (data) => {
    router.push({
      name: isCustomerPortal.value ? "TicketCustomer" : "TicketAgent",
      params: {
        ticketId: data.name,
      },
    });
    if (isManager) {
      updateOnboardingStep?.("create_first_ticket", true, false, () =>
        localStorage.setItem("firstTicket", data.name)
      );
    }
  },
});

function sanitize(html: string) {
  return sanitizeHtml(html, {
    allowedTags: sanitizeHtml.defaults.allowedTags.concat(["img"]),
  });
}

const breadcrumbs = computed(() => {
  const items = [
    {
      label: __("Tickets"),
      route: {
        name: isCustomerPortal.value ? "TicketsCustomer" : "TicketsAgent",
      },
    },
    {
      label: __("New Ticket"),
      route: {
        name: "TicketNew",
      },
    },
  ];
  return items;
});

usePageMeta(() => ({
  title: __("New Ticket"),
}));

onMounted(() => {
  capture("new_ticket_page", {
    data: {
      user: userID,
    },
  });
});
</script>
