<template>
  <form @submit.prevent="handleSubmit" class="p-6 bg-white shadow-md rounded-md">
    <h3 class="text-xl font-semibold mb-4">{{ formTitle }}</h3>
    <div v-for="field in formSchema.fields" :key="field.id" class="mb-4">
      
      <label v-if="field.type !== 'hidden'" :for="field.id" class="block text-gray-700 text-sm font-bold mb-2">
        {{ field.label }}
      </label>

      <input v-if="['text', 'email', 'password', 'number', 'url', 'tel', 'date', 'time', 'datetime-local', 'color', 'range'].includes(field.type)"
        :type="field.type"
        v-model="formData[field.id]"
        :id="field.id"
        :placeholder="field.placeholder"
        :min="field.min"
        :max="field.max"
        :step="field.step"
        class="shadow appearance-none border rounded w-full py-2 px-3 text-gray-700 leading-tight focus:outline-none focus:shadow-outline"
      />
      
      <textarea v-if="field.type === 'textarea'"
        v-model="formData[field.id]"
        :id="field.id"
        :placeholder="field.placeholder"
        class="shadow appearance-none border rounded w-full py-2 px-3 text-gray-700 leading-tight focus:outline-none focus:shadow-outline"
      ></textarea>
      
      <div v-if="field.type === 'checkbox'" class="flex items-center">
        <input type="checkbox" v-model="formData[field.id]" :id="field.id" class="mr-2 leading-tight">
        <label :for="field.id" class="text-sm">{{ field.label }}</label>
      </div>
      
      <div v-if="field.type === 'radio'" class="flex space-x-4">
        <div v-for="option in field.options" :key="option" class="flex items-center">
          <input type="radio" :id="`${field.id}-${option}`" :name="field.id" :value="option" v-model="formData[field.id]" class="mr-2 leading-tight">
          <label :for="`${field.id}-${option}`" class="text-sm">{{ option }}</label>
        </div>
      </div>
      
      <select v-if="field.type === 'select'"
        v-model="formData[field.id]"
        :id="field.id"
        class="shadow border rounded w-full py-2 px-3 text-gray-700 leading-tight focus:outline-none focus:shadow-outline"
      >
        <option value="" disabled>{{ field.placeholder }}</option>
        <option v-for="option in field.options" :key="option.value" :value="option.value">
          {{ option.text }}
        </option>
      </select>
      
      <input v-if="field.type === 'file'"
        type="file"
        @change="handleFileUpload($event, field.id)"
        :id="field.id"
        class="block w-full text-sm text-gray-500 file:mr-4 file:py-2 file:px-4 file:rounded-full file:border-0 file:text-sm file:font-semibold file:bg-blue-50 file:text-blue-700 hover:file:bg-blue-100"
      />

      <input v-if="field.type === 'hidden'"
        type="hidden"
        :id="field.id"
        :value="field.value"
      />

    </div>
    
    <div class="flex items-center justify-between">
      <button type="submit" class="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded focus:outline-none focus:shadow-outline">
        Submit
      </button>
    </div>
  </form>
</template>

<script setup>
import { ref, onMounted, defineProps } from 'vue';
import axios from 'axios';

const props = defineProps({
  formSchema: Object,
  formTitle: String,
});

const formData = ref({});

const handleFileUpload = (event, fieldId) => {
  formData.value[fieldId] = event.target.files[0];
};

const fetchOptions = async (field) => {
  if (field.source_api) {
    try {
      const response = await axios.get(field.source_api);
      field.options = response.data.map(item => ({
        value: item[field.value_key],
        text: item[field.display_key]
      }));
    } catch (error) {
      console.error(`Gagal mengambil data untuk ${field.id}:`, error);
    }
  }
};

onMounted(() => {
  props.formSchema.fields.forEach(field => {
    // Inisialisasi nilai default
    if (field.type === 'checkbox') {
      formData.value[field.id] = false;
    } else if (field.type === 'hidden') {
      formData.value[field.id] = field.value;
    } else {
      formData.value[field.id] = '';
    }

    if (field.type === 'select') {
      fetchOptions(field);
    }
  });
});

const handleSubmit = () => {
  console.log('Data formulir berhasil disubmit:', formData.value);
  // Logika untuk mengirim data ke backend
};
</script>