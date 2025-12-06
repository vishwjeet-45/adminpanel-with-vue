<template>
  <div
    v-if="show"
    class="fixed inset-0 bg-black bg-opacity-40 flex items-center justify-center z-50"
  >
    <div class="bg-white w-full max-w-lg rounded shadow-lg p-6 relative">
      <h2 class="text-xl font-semibold mb-4">{{ title }}</h2>

      <!-- DYNAMIC FORM -->
      <form @submit.prevent="submit">
        <div v-for="(field, key) in fields" :key="key" class="mb-4">
          <label class="block mb-1 text-sm font-medium">{{ field.label }}</label>

          <!-- TEXT INPUT -->
          <input
            v-if="field.type === 'text'"
            type="text"
            v-model="form[key]"
            class="border rounded px-3 py-2 w-full"
          />

          <!-- EMAIL -->
          <input
            v-if="field.type === 'email'"
            type="email"
            v-model="form[key]"
            class="border rounded px-3 py-2 w-full"
          />

          <!-- TEXTAREA -->
          <textarea
            v-if="field.type === 'textarea'"
            v-model="form[key]"
            class="border rounded px-3 py-2 w-full"
          ></textarea>

          <!-- SELECT OPTIONS -->
          <select
            v-if="field.type === 'select'"
            v-model="form[key]"
            class="border rounded px-3 py-2 w-full"
          >
            <option
              v-for="option in field.options"
              :value="option.value"
              :key="option.value"
            >
              {{ option.label }}
            </option>
          </select>
        </div>

        <div class="mt-4 text-right">
          <button
            type="button"
            @click="$emit('close')"
            class="px-4 py-2 bg-gray-500 text-white rounded mr-2"
          >
            Cancel
          </button>

          <button
            type="submit"
            class="px-4 py-2 bg-blue-600 text-white rounded"
          >
            Update
          </button>
        </div>
      </form>
    </div>
  </div>
</template>

<script setup>
import { reactive, watch } from "vue";
import { router } from "@inertiajs/vue3";

const props = defineProps({
  show: Boolean,
  title: String,
  fields: Object,      // Dynamic fields
  model: Object,       // Loaded record
  updateUrl: String,   // Example: `/admin/users/5`
  method: { type: String, default: "put" }
});

const emit = defineEmits(["close"]);

let form = reactive({});

// Load data into form when modal opens
watch(
  () => props.model,
  () => {
    Object.assign(form, props.model);
  },
  { deep: true, immediate: true }
);

function submit() {
  router.visit(props.updateUrl, {
    method: props.method,
    data: form,
    onSuccess: () => emit("close")
  });
}
</script>
