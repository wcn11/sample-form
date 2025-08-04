<template>
  <form @submit.prevent="handleSubmit" class="p-6 bg-white shadow-md rounded-md">
    <h3 class="text-xl font-semibold mb-4">Formulir Statis: Semua Tipe Input</h3>

    <div class="mb-4">
      <label for="nama_lengkap" class="block text-gray-700 text-sm font-bold mb-2">Nama Lengkap</label>
      <input type="text" id="nama_lengkap" v-model="formData.nama_lengkap" placeholder="Masukkan nama lengkap" class="shadow appearance-none border rounded w-full py-2 px-3 text-gray-700" />
    </div>

    <div class="mb-4">
      <label for="email" class="block text-gray-700 text-sm font-bold mb-2">Email</label>
      <input type="email" id="email" v-model="formData.email" placeholder="Masukkan email Anda" class="shadow appearance-none border rounded w-full py-2 px-3 text-gray-700" />
    </div>

    <div class="mb-4">
      <label for="password" class="block text-gray-700 text-sm font-bold mb-2">Password</label>
      <input type="password" id="password" v-model="formData.password" placeholder="Masukkan password" class="shadow appearance-none border rounded w-full py-2 px-3 text-gray-700" />
    </div>

    <div class="mb-4">
      <label for="pilih_user" class="block text-gray-700 text-sm font-bold mb-2">Pilih Pengguna</label>
      <select id="pilih_user" v-model="formData.pilih_user" class="shadow border rounded w-full py-2 px-3 text-gray-700">
        <option value="" disabled>-- Pilih Pengguna --</option>
        <option v-for="user in users" :key="user.id" :value="user.id">{{ user.name }}</option>
      </select>
    </div>

    <div class="mb-4">
      <label for="pilih_post" class="block text-gray-700 text-sm font-bold mb-2">Pilih Post</label>
      <select id="pilih_post" v-model="formData.pilih_post" class="shadow border rounded w-full py-2 px-3 text-gray-700">
        <option value="" disabled>-- Pilih Post --</option>
        <option v-for="post in posts" :key="post.id" :value="post.id">{{ post.title }}</option>
      </select>
    </div>

    <div class="mb-4">
      <label for="umur" class="block text-gray-700 text-sm font-bold mb-2">Umur</label>
      <input type="number" id="umur" v-model="formData.umur" placeholder="Masukkan umur" class="shadow appearance-none border rounded w-full py-2 px-3 text-gray-700" />
    </div>
    <div class="mb-4">
      <label for="tanggal_lahir" class="block text-gray-700 text-sm font-bold mb-2">Tanggal Lahir</label>
      <input type="date" id="tanggal_lahir" v-model="formData.tanggal_lahir" class="shadow appearance-none border rounded w-full py-2 px-3 text-gray-700" />
    </div>
    <div class="mb-4">
      <label for="biografi" class="block text-gray-700 text-sm font-bold mb-2">Biografi</label>
      <textarea id="biografi" v-model="formData.biografi" placeholder="Ceritakan tentang diri Anda" class="shadow appearance-none border rounded w-full py-2 px-3 text-gray-700"></textarea>
    </div>
    <div class="mb-4">
      <div class="flex items-center">
        <input type="checkbox" id="setuju_syarat" v-model="formData.setuju_syarat" class="mr-2 leading-tight" />
        <label for="setuju_syarat" class="text-sm">Setuju dengan Syarat & Ketentuan?</label>
      </div>
    </div>
    <div class="mb-4">
      <span class="block text-gray-700 text-sm font-bold mb-2">Jenis Kelamin</span>
      <div class="flex space-x-4">
        <div class="flex items-center">
          <input type="radio" id="laki_laki" name="jenis_kelamin" value="Laki-laki" v-model="formData.jenis_kelamin" class="mr-2 leading-tight" />
          <label for="laki_laki" class="text-sm">Laki-laki</label>
        </div>
        <div class="flex items-center">
          <input type="radio" id="perempuan" name="jenis_kelamin" value="Perempuan" v-model="formData.jenis_kelamin" class="mr-2 leading-tight" />
          <label for="perempuan" class="text-sm">Perempuan</label>
        </div>
      </div>
    </div>
    <div class="mb-4">
      <label for="foto_profil" class="block text-gray-700 text-sm font-bold mb-2">Foto Profil</label>
      <input type="file" id="foto_profil" @change="handleFileUpload" class="block w-full text-sm text-gray-500 file:mr-4 file:py-2 file:px-4 file:rounded-full file:border-0 file:text-sm file:font-semibold file:bg-blue-50 file:text-blue-700 hover:file:bg-blue-100" />
    </div>
    <div class="mb-4">
      <label for="level_kepuasan" class="block text-gray-700 text-sm font-bold mb-2">Tingkat Kepuasan: {{ formData.level_kepuasan }}</label>
      <input type="range" id="level_kepuasan" v-model="formData.level_kepuasan" min="1" max="10" step="1" class="w-full h-2 bg-gray-200 rounded-lg appearance-none cursor-pointer" />
    </div>
    <div class="mb-4">
      <label for="warna_favorit" class="block text-gray-700 text-sm font-bold mb-2">Warna Favorit</label>
      <input type="color" id="warna_favorit" v-model="formData.warna_favorit" class="w-16 h-10" />
    </div>
    <div class="mb-4">
      <label for="website" class="block text-gray-700 text-sm font-bold mb-2">Website</label>
      <input type="url" id="website" v-model="formData.website" placeholder="https://example.com" class="shadow appearance-none border rounded w-full py-2 px-3 text-gray-700" />
    </div>
    <div class="mb-4">
      <label for="nomor_telepon" class="block text-gray-700 text-sm font-bold mb-2">Nomor Telepon</label>
      <input type="tel" id="nomor_telepon" v-model="formData.nomor_telepon" placeholder="0812-3456-7890" class="shadow appearance-none border rounded w-full py-2 px-3 text-gray-700" />
    </div>
    <div class="mb-4">
      <label for="waktu_janji" class="block text-gray-700 text-sm font-bold mb-2">Waktu Janji</label>
      <input type="time" id="waktu_janji" v-model="formData.waktu_janji" class="shadow appearance-none border rounded w-full py-2 px-3 text-gray-700" />
    </div>
    <div class="mb-4">
      <label for="tanggal_waktu_janji" class="block text-gray-700 text-sm font-bold mb-2">Tanggal dan Waktu Janji</label>
      <input type="datetime-local" id="tanggal_waktu_janji" v-model="formData.tanggal_waktu_janji" class="shadow appearance-none border rounded w-full py-2 px-3 text-gray-700" />
    </div>

    <input type="hidden" id="id_pengguna" v-model="formData.id_pengguna" />

    <div class="flex items-center justify-between">
      <button type="submit" class="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded">
        Submit
      </button>
    </div>
  </form>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';

const formData = ref({
  nama_lengkap: '',
  email: '',
  password: '',
  umur: null,
  tanggal_lahir: '',
  biografi: '',
  setuju_syarat: false,
  jenis_kelamin: '',
  pilih_user: '',
  pilih_post: '',
  foto_profil: null,
  level_kepuasan: 5,
  warna_favorit: '#000000',
  website: '',
  nomor_telepon: '',
  waktu_janji: '',
  tanggal_waktu_janji: '',
  id_pengguna: 'user-123',
});

const users = ref([]);
const posts = ref([]);

// Fungsi untuk mengambil data pengguna dari API
const fetchStaticUsers = async () => {
  try {
    const response = await axios.get('https://jsonplaceholder.typicode.com/users');
    users.value = response.data;
  } catch (error) {
    console.error('Gagal mengambil data pengguna:', error);
  }
};

// Fungsi untuk mengambil data post dari API
const fetchStaticPosts = async () => {
  try {
    const response = await axios.get('https://jsonplaceholder.typicode.com/posts?_limit=3');
    posts.value = response.data;
  } catch (error) {
    console.error('Gagal mengambil data posts:', error);
  }
};

const handleFileUpload = (event) => {
  formData.value.foto_profil = event.target.files[0];
};

const handleSubmit = () => {
  console.log('Data formulir statis berhasil disubmit:', formData.value);
};

// Panggil fungsi pengambilan data saat komponen dimuat
onMounted(() => {
  fetchStaticUsers();
  fetchStaticPosts();
});
</script>