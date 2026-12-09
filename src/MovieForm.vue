<script setup>
import { ref } from "vue";

const props = defineProps({modelValue: Object})
const emit = defineEmits(['submit', 'cancel'])

const localForm = ref({
  name: "",
  description: "",
  image: "",
  inTheaters: false,
  ...props.modelValue,
  genres: props.modelValue?.genres ? [...props.modelValue.genres] : []
})

const genres = [
  { text: "Drama", value: "Drama" },
  { text: "Crime", value: "Crime" },
  { text: "Action", value: "Action" },
  { text: "Comedy", value: "Comedy" },
];

const errors = ref({
  name: null,
  description: null,
  image: null,
  inTheaters: null,
  genres: null,
});

const validations = {
  name: "required",
  genres: "required",
};

const validationRules = (rule) => {
  if (rule === "required") return /^ *$/;

  return null;
};

function validate() {
  let valid = true;
  clearErrors();
  for (const [field, rule] of Object.entries(validations)) {
    const validation = validationRules(rule);
    if (validation) {
      if (validation.test(localForm.value[field] || "")) {
        errors.value[field] = `${field} is ${rule}`;
        valid = false;
      }
    }
  }

  return valid;
}

function clearErrors() {
  errors.value.name = null;
  errors.value.description = null;
  errors.value.image = null;
  errors.value.genres = null;
  errors.value.inTheaters = null;
}

function handleSubmit() {
  if (validate()) {
    emit('submit', { ...localForm.value })
  }
}

</script>

<template>
  <div class="modal-wrapper">
      <div class="modal-wrapper-inner">
      <form @submit.prevent="handleSubmit">
        <input type="hidden" name="id" v-model="localForm.id" />
        <div class="movie-form-input-wrapper">
          <label for="name">Name</label>
          <input
            type="text"
            name="name"
            v-model="localForm.name"
            class="movie-form-input"
          />
          <span class="movie-form-error">{{ errors.name }}</span>
        </div>
        <div class="movie-form-input-wrapper">
          <label for="description">Description</label>
          <textarea
            type="text"
            name="description"
            v-model="localForm.description"
            class="movie-form-textarea"
          />
          <span class="movie-form-error">{{ errors.description }}</span>
        </div>
        <div class="movie-form-input-wrapper">
          <label for="image">Image</label>
          <input
            type="text"
            name="image"
            v-model="localForm.image"
            class="movie-form-input"
          />
          <span class="movie-form-error">{{ errors.image }}</span>
        </div>
        <div class="movie-form-input-wrapper">
          <label for="genre">Genres</label>
          <select
            name="genre"
            v-model="localForm.genres"
            class="movie-form-input"
            multiple
          >
            <option
              v-for="option in genres"
              :key="option.value"
              :value="option.value"
            >
              {{ option.text }}
            </option>
          </select>
          <span class="movie-form-error">
            {{ errors.genres }}
          </span>
        </div>
        <div class="movie-form-input-wrapper">
          <label for="genre" class="movie-form-checkbox-label">
            <input
              type="checkbox"
              v-model="localForm.inTheaters"
              :true-value="true"
              :false-value="false"
              class="movie-form-checkbox"
            />
            <span>In theaters</span>
          </label>
          <span class="movie-form-error">
            {{ errors.inTheaters }}
          </span>
        </div>
        <div class="movie-form-actions-wrapper">
          <button type="button" class="button" @click="$emit('cancel')">
            Cancel
          </button>

          <button type="submit" class="button-primary" @click="handleSubmit">
            <span v-if="localForm.id">Update</span>
            <span v-else>Create</span>
          </button>
        </div>
      </form>
    </div>  
  </div>
</template>
