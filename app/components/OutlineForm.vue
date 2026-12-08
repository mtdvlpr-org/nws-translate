<template>
  <UForm
    v-if="outline.title"
    :state="state"
    :schema="schema"
    class="flex flex-col gap-4"
    @submit="onSubmit"
  >
    <UFormField
      name="title"
      :description="outline.title"
      :label="outline.number ? `Lezing nr. ${outline.number}` : `Speciale lezing ${outline.date}`"
    >
      <UInput v-model="state.title" required class="w-full" />
    </UFormField>
    <UFormField
      v-if="outline.updated"
      hint="m/yy"
      name="updated"
      label="Bijgewerkt op"
      :description="outline.updated"
    >
      <UInput v-model="state.updated" required class="w-full" />
    </UFormField>
    <UFormField
      v-if="outline.notes || state.notes"
      name="notes"
      label="Opmerking"
      :description="outline.notes"
    >
      <UTextarea v-model="state.notes" :rows="1" autoresize class="w-full" />
    </UFormField>
    <div class="flex gap-2">
      <UButton class="w-fit" type="submit" label="Opslaan" />
      <UButton
        v-if="!outline.notes && !state.notes && !!translation?.notes"
        type="reset"
        class="w-fit"
        label="Reset"
        color="neutral"
        variant="subtle"
        @click="reset"
      />
    </div>
  </UForm>
</template>
<script setup lang="ts">
import type { FormSubmitEvent } from "@nuxt/ui";

import { z } from "zod";

const props = defineProps<{
  outline: Outline;
}>();

const jsonStore = useJsonStore();

const translation = computed(() =>
  jsonStore.translations.outlines?.find(
    (s) => !!s.number && s.number === props.outline.number,
  ) ?? jsonStore.translations.outlines?.find(
    (s) => !!s.date && s.date === props.outline.date,
  ),
);

const schema = z.object({
  notes: z.string().optional(),
  title: z.string(),
  updated: z.string().optional(),
});

type Schema = z.infer<typeof schema>;

const state = reactive<Partial<Schema>>({
  notes: translation.value?.notes,
  title: translation.value?.title,
  updated: translation.value?.updated,
});

const reset = () => {
  state.notes = translation.value?.notes;
  state.title = translation.value?.title;
  state.updated = translation.value?.updated;
};

const { showSuccess } = useFlash();

function onSubmit(event: FormSubmitEvent<Schema>) {
  console.log('submit', event)
  const outlines: Outlines =
    jsonStore.originals.outlines?.map((original): Outline => {
      const translation = jsonStore.translations.outlines?.find(
        (s) => !!s.number && s.number === original.number,
      ) ?? jsonStore.translations.outlines?.find(
        (s) => !!s.date && s.date === original.date,
      );

      if (!!original.number && original.number !== props.outline.number) {
        return (
          translation ?? { number: original.number, title: "", updated: "" }
        );
      }

      if (!!original.date && original.date !== props.outline.date) {
        return (
          translation ?? { date: original.date, title: "" }
        );
      }

      return translation
        ? {
            ...translation,
            ...event.data,
            notes: event.data.notes || undefined,
          } as Outline
        : { ...original, ...event.data, notes: event.data.notes || undefined } as Outline;
    }) ?? [];

  jsonStore.setTranslations({ outlines }, "outlines");
  showSuccess({ description: "Schema opgeslagen.", id: "outline-saved" });
}
</script>
