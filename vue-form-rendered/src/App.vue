<template>
  <div class="container mx-auto p-8">
    <h1 class="text-3xl font-bold mb-8">Daftar Formulir</h1>

    <div class="mb-8">
      <DynamicForm
        :formSchema="formSchemaText"
        formTitle="Formulir 1: Data Pribadi"
      />
    </div>

    <div class="mb-8">
      <DynamicForm
        :formSchema="formSchemaAllTypes"
        formTitle="Formulir Contoh Semua Tipe Input"
      />
    </div>

    <div class="mb-8">
      <DynamicForm
        :formSchema="formSchemaSelectUsers"
        formTitle="Formulir 19: Pilih Pengguna"
      />
    </div>

    <div class="mb-8">
      <DynamicForm
        :formSchema="formSchemaSelectPosts"
        formTitle="Formulir 20: Pilih Post"
      />
    </div>
  </div>
</template>

<script setup>
import DynamicForm from "./components/DynamicForm.vue";
import { ref } from "vue";

// Skema untuk formulir dengan tipe teks
const formSchemaText = ref({
  fields: [
    { id: "nama_lengkap", label: "Nama Lengkap", type: "text", placeholder: "Masukkan nama lengkap" },
    { id: "email", label: "Email", type: "email", placeholder: "Masukkan email" },
    { id: "nomor_telepon", label: "Nomor Telepon", type: "tel", placeholder: "Masukkan nomor telepon" },
  ],
});

// Skema yang sudah diperbaiki untuk semua tipe input
const formSchemaAllTypes = ref({
  fields: [
    { id: "email_anda", label: "Email", type: "email", placeholder: "Masukkan email Anda" },
    { id: "password", label: "Password", type: "password", placeholder: "Masukkan password" },
    { id: "umur", label: "Umur", type: "number", placeholder: "Masukkan umur" },
    { id: "tanggal_lahir", label: "Tanggal Lahir", type: "date" },
    { id: "biografi", label: "Biografi", type: "textarea", placeholder: "Ceritakan tentang diri Anda" },
    { id: "setuju_syarat", label: "Setuju dengan Syarat & Ketentuan?", type: "checkbox" },
    { id: "jenis_kelamin", label: "Jenis Kelamin", type: "radio", options: ["Laki-laki", "Perempuan"] },
    { id: "foto_profil", label: "Foto Profil", type: "file" },
    { id: "level_kepuasan", label: "Tingkat Kepuasan", type: "range", min: 1, max: 10, step: 1 },
    { id: "warna_favorit", label: "Warna Favorit", type: "color" },
    { id: "website", label: "Website", type: "url", placeholder: "https://example.com" },
    { id: "nomor_hp", label: "Nomor Telepon", type: "tel", placeholder: "0812-3456-7890" },
    { id: "waktu_janji", label: "Waktu Janji", type: "time" },
    { id: "tanggal_waktu_janji", label: "Tanggal dan Waktu Janji", type: "datetime-local" },
    { id: "id_pengguna", type: "hidden", value: "user-123" },
  ],
});


// Skema untuk 2 formulir dengan tipe select dari API
const formSchemaSelectUsers = ref({
  fields: [
    {
      id: "pilih_user",
      label: "Pilih Pengguna",
      type: "select",
      placeholder: "-- Pilih Pengguna --",
      source_api: "https://jsonplaceholder.typicode.com/users",
      value_key: "id",
      display_key: "name",
      options: [],
    },
  ],
});

const formSchemaSelectPosts = ref({
  fields: [
    {
      id: "pilih_post",
      label: "Pilih Post",
      type: "select",
      placeholder: "-- Pilih Post --",
      source_api: "https://jsonplaceholder.typicode.com/posts",
      value_key: "id",
      display_key: "title",
      options: [],
    },
  ],
});
</script>