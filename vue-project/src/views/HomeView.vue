<template>
  <div>
    <!-- navbar -->
    <div
      class="flex px-5 sm:px-15 md:px-20 lg:px-30 py-5 md:py-4 shadow-2xl  w-full fixed top-0 bg-white justify-between items-center">
      <h1 class="text-lg sm:text-2xl font-bold">Qur'anFhrull</h1>
      <div class="md:flex items-center justify-center gap-8 hidden">
        <a href="" class="hover:text-gray-300">Beranda</a>
        <a href="" class=" hover:text-gray-300">Doa</a>
        <div
          class="border flex gap-3 justify-center items-center bg-gray-800 px-3 py-2 rounded-3xl md:hidden sm:hidden lg:flex">
          <input class="h-6 placeholder:text-gray-400 placeholder:text-sm focus:outline-none text-gray-400" type="text" placeholder="Cari Surat...">
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" class="size-5">
            <path fill-rule="evenodd"
              d="M9 3.5a5.5 5.5 0 1 0 0 11 5.5 5.5 0 0 0 0-11ZM2 9a7 7 0 1 1 12.452 4.391l3.328 3.329a.75.75 0 1 1-1.06 1.06l-3.329-3.328A7 7 0 0 1 2 9Z"
              clip-rule="evenodd" />
          </svg>
        </div>
      </div>

      <div class="md:flex justify-center items-center gap-7 hidden">
        <div class="flex py-2 px-2 border gap-3 rounded-lg justify-center items-center">
          <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5"
            stroke="currentColor" class="size-5">
            <path stroke-linecap="round" stroke-linejoin="round"
              d="M12 21a9.004 9.004 0 0 0 8.716-6.747M12 21a9.004 9.004 0 0 1-8.716-6.747M12 21c2.485 0 4.5-4.03 4.5-9S14.485 3 12 3m0 18c-2.485 0-4.5-4.03-4.5-9S9.515 3 12 3m0 0a8.997 8.997 0 0 1 7.843 4.582M12 3a8.997 8.997 0 0 0-7.843 4.582m15.686 0A11.953 11.953 0 0 1 12 10.5c-2.998 0-5.74-1.1-7.843-2.918m15.686 0A8.959 8.959 0 0 1 21 12c0 .778-.099 1.533-.284 2.253m0 0A17.919 17.919 0 0 1 12 16.5c-3.162 0-6.133-.815-8.716-2.247m0 0A9.015 9.015 0 0 1 3 12c0-1.605.42-3.113 1.157-4.418" />
          </svg>
          <span>🇮🇩</span>

        </div>

        <div class="bg-gray-300 w-12 p-0.5 rounded-2xl">
          <div class="bg-white w-5 h-5 rounded-full shadow-md transform transition-transform duration-300"
            :class="isOn ? 'translate-x-8' : 'translate-x-0'">
          </div>
        </div>

        <div
          @click="dark = !dark" class="p-2 shadow-md bg-gray-200 hover:bg-gray-300 flex items-center justify-center cursor-pointer rounded-full">
          <svg v-if="dark" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="size-5">
  <path stroke-linecap="round" stroke-linejoin="round" d="M12 3v2.25m6.364.386-1.591 1.591M21 12h-2.25m-.386 6.364-1.591-1.591M12 18.75V21m-4.773-4.227-1.591 1.591M5.25 12H3m4.227-4.773L5.636 5.636M15.75 12a3.75 3.75 0 1 1-7.5 0 3.75 3.75 0 0 1 7.5 0Z" />
</svg>
          <svg v-else xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5"
            stroke="currentColor" class="size-5">
            <path stroke-linecap="round" stroke-linejoin="round"
              d="M21.752 15.002A9.72 9.72 0 0 1 18 15.75c-5.385 0-9.75-4.365-9.75-9.75 0-1.33.266-2.597.748-3.752A9.753 9.753 0 0 0 3 11.25C3 16.635 7.365 21 12.75 21a9.753 9.753 0 0 0 9.002-5.998Z" />
          </svg>

        </div>
      </div>

      <!-- hamburger -->
      <div @click="openHamb" class="flex md:hidden">
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" class="size-5">
          <path fill-rule="evenodd"
            d="M2 4.75A.75.75 0 0 1 2.75 4h14.5a.75.75 0 0 1 0 1.5H2.75A.75.75 0 0 1 2 4.75ZM2 10a.75.75 0 0 1 .75-.75h14.5a.75.75 0 0 1 0 1.5H2.75A.75.75 0 0 1 2 10Zm0 5.25a.75.75 0 0 1 .75-.75h14.5a.75.75 0 0 1 0 1.5H2.75a.75.75 0 0 1-.75-.75Z"
            clip-rule="evenodd" />
        </svg>
      </div>

      <!-- content hamburger -->
      <div v-if="menuOpen" class="py-3 space-y-5 bg-white top-0 shadow-2xl  absolute w-full left-0 px-5">

        <div class="flex justify-between items-center">
          <div class="flex border p-2 rounded-full">
            <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5"
              stroke="currentColor" class="size-6">
              <path stroke-linecap="round" stroke-linejoin="round"
                d="M21.752 15.002A9.72 9.72 0 0 1 18 15.75c-5.385 0-9.75-4.365-9.75-9.75 0-1.33.266-2.597.748-3.752A9.753 9.753 0 0 0 3 11.25C3 16.635 7.365 21 12.75 21a9.753 9.753 0 0 0 9.002-5.998Z" />
            </svg>
          </div>
          <svg @click="closeHamb" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="size-6">
            <path fill-rule="evenodd"
              d="M5.47 5.47a.75.75 0 0 1 1.06 0L12 10.94l5.47-5.47a.75.75 0 1 1 1.06 1.06L13.06 12l5.47 5.47a.75.75 0 1 1-1.06 1.06L12 13.06l-5.47 5.47a.75.75 0 0 1-1.06-1.06L10.94 12 5.47 6.53a.75.75 0 0 1 0-1.06Z"
              clip-rule="evenodd" />
          </svg>
        </div>

        <div class="flex flex-col justify-end items-end text-sm font-bold space-y-4">
          <a href="">Beranda</a>
          <a href="">Doa</a>
          <a href="">Setting</a>
        </div>

        <div class="flex justify-end mt-8 items-center gap-5">
          <div class="flex py-1.5 px-1 border gap-3 rounded-lg justify-center items-center">
            <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5"
              stroke="currentColor" class="size-5">
              <path stroke-linecap="round" stroke-linejoin="round"
                d="M12 21a9.004 9.004 0 0 0 8.716-6.747M12 21a9.004 9.004 0 0 1-8.716-6.747M12 21c2.485 0 4.5-4.03 4.5-9S14.485 3 12 3m0 18c-2.485 0-4.5-4.03-4.5-9S9.515 3 12 3m0 0a8.997 8.997 0 0 1 7.843 4.582M12 3a8.997 8.997 0 0 0-7.843 4.582m15.686 0A11.953 11.953 0 0 1 12 10.5c-2.998 0-5.74-1.1-7.843-2.918m15.686 0A8.959 8.959 0 0 1 21 12c0 .778-.099 1.533-.284 2.253m0 0A17.919 17.919 0 0 1 12 16.5c-3.162 0-6.133-.815-8.716-2.247m0 0A9.015 9.015 0 0 1 3 12c0-1.605.42-3.113 1.157-4.418" />
            </svg>
            <span>🇮🇩</span>
          </div>

          <svg @click="openSear" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" class="size-6">
            <path fill-rule="evenodd"
              d="M9 3.5a5.5 5.5 0 1 0 0 11 5.5 5.5 0 0 0 0-11ZM2 9a7 7 0 1 1 12.452 4.391l3.328 3.329a.75.75 0 1 1-1.06 1.06l-3.329-3.328A7 7 0 0 1 2 9Z"
              clip-rule="evenodd" />
          </svg>


          <div class="bg-gray-300 w-12 p-0.5 rounded-2xl">
            <div class="bg-white w-5 h-5 rounded-full shadow-md transform transition-transform duration-300"
              :class="isOn ? 'translate-x-8' : 'translate-x-0'">
            </div>
          </div>
        </div>


        <div v-if="searchMenu" class="border px-2 py-1.5 mt-8 rounded-3xl w-full">
          <input type="text" placeholder="Cari Surat..." class="w-full placeholder:text-gray-400 focus:outline-none ">
        </div>

      </div>
      <!-- content hamburger end -->
    </div>
    <!-- end navbar -->

    <!-- sec dekstop-->
    <div class="md:flex hidden gap-5 justify-center h-full lg:mb-15 mb-25 lg:h-screen ">
      <div class="mt-25 lg:flex w-3xl gap-5 justify-center">

        <div class="w-full overflow-y-auto h-160 py-2 px-3 rounded-2xl shadow-2xl">
          <div v-for="item in saveData" :key="item.nomor"
            class="border mb-2 px-2 py-3 hover:bg-green-700 hover:text-white cursor-pointer rounded-2xl">
            <div class="">
              <div class="flex gap-0.5">
                <span class="font-bold">{{ convertToArabic(item.nomor) }}.</span>
                <span class="font-bold">{{ item.namaLatin }}</span>
              </div>
              <div class="flex justify-between w-full">
                <span>{{ item.nama }}</span>
                <span>{{ item.jumlahAyat }} Ayat</span>
              </div>
            </div>
          </div>
        </div>

        <div class="w-full lg:w-7xl mt-10 lg:mt-0">

          <div class="shadow-2xl hidden lg:flex justify-between items-center bg-white p-10 rounded-xl h-35">
            <div class="flex flex-col items-center justify-center cursor-pointer">
              <div class="bg-gray-300 rounded-full inline-block">
                <img src="../assets/img/alquran.png" alt="" class="w-15 h-15 object-cover">
              </div>
              <p class="text-sm mt-1">Al-Qur'an</p>
            </div>
            <div class="flex flex-col items-center justify-center cursor-pointer">
              <div class="bg-gray-300 rounded-full inline-block">
                <img src="../assets/img/sholat.png" alt="" class="w-15 h-15 object-cover">
              </div>
              <p class="text-sm mt-1">Yasin</p>
            </div>
            <div class="flex flex-col items-center justify-center cursor-pointer">
              <div class="bg-gray-300 rounded-full inline-block overflow-hidden">
                <img src="../assets/img/doa.png" alt="" class="w-15 h-15 object-cover">
              </div>
              <p class="text-sm mt-1">Doa</p>
            </div>
          </div>

          <div class="flex lg:mt-5 flex-col justify-center items-center space-y-5">
            <h1 class="text-4xl lg:hidden font-thin">Hallo Selamat Datang</h1>
            <h1 class="font-bold text-xl">Surah Favorit</h1>
            <div class="flex gap-3 flex-wrap justify-center">
              <a class="px-5 py-2 border rounded-4xl text-md hover:bg-gray-100 hover:border-green-500 hover:text-green-500 flex items-center justify-center"
                href="">Yasin</a>
              <a class="px-5 py-2 border rounded-4xl text-md hover:bg-gray-100 hover:border-green-500 hover:text-green-500 flex items-center justify-center"
                href="">Al-Fatihah</a>
              <a class="px-5 py-2 border rounded-4xl text-md hover:bg-gray-100 hover:border-green-500 hover:text-green-500 flex items-center justify-center"
                href="">Ar-Rahman</a>
              <a class="px-5 py-2 border rounded-4xl text-md hover:bg-gray-100 hover:border-green-500 hover:text-green-500 flex items-center justify-center"
                href="">Al-Mulk</a>
              <a class="px-5 py-2 border rounded-4xl text-md hover:bg-gray-100 hover:border-green-500 hover:text-green-500 flex items-center justify-center"
                href="">Al-Khaf</a>
            </div>
          </div>

          <div
            class="flex items-center justify-center flex-col px-4 lg:px-5 py-7 mt-5 shadow-2xl rounded-xl space-y-5 max-w-6xl mx-auto">
            <h1 class="text-lg font-bold mt-5">Akan Datang</h1>

            <div class="flex flex-wrap justify-center gap-5 w-full mt-5">
              <div class="lg:w-22 flex-1/5 px-3 py-3 flex flex-col items-center rounded-xl shadow-xl bg-white">
                <img class="w-full h-25 object-cover rounded-2xl" src="../assets/img/mindful.avif" alt="">
                <h1 class="font-bold mt-4 text-center">Mindful Fasting</h1>
              </div>

              <div class="lg:w-22 flex-1/5 px-3 py-3 flex flex-col items-center rounded-xl shadow-xl bg-white">
                <img class="w-full h-25 object-cover rounded-2xl" src="../assets/img/iron.avif" alt="">
                <h1 class="font-bold mt-4 text-center">Iron Healing</h1>
              </div>

              <div class="lg:w-22 flex-1/5 px-3 py-3 flex flex-col items-center rounded-xl shadow-xl bg-white">
                <img class="w-full h-25 object-cover rounded-2xl" src="../assets/img/ramadhan.avif" alt="">
                <h1 class="font-bold mt-4 text-center">Ramadan</h1>
              </div>

              <div class="lg:w-22 flex-1/5 px-3 py-3 flex flex-col items-center rounded-xl shadow-xl bg-white">
                <img class="w-full h-25 object-cover rounded-2xl" src="../assets/img/tuntunan.png" alt="">
                <h1 class="font-bold mt-4 text-center">Tuntunan Sholat</h1>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
    <!-- ss -->

    <!-- mobile -->
    <div class="h-screen flex flex-col px-5 md:hidden">

      <div class="mt-16 flex flex-col items-center space-y-2">
        <div class="object-cover">
          <img class="w-full h-auto" src="../assets/img/rmdhnMobile.png" alt="">
        </div>
        <h1 class="text-3xl font-bold">Qur'anFhrull</h1>
        <div class="object-cover">
          <img src="../assets/img/quranMobile.png" alt="">
        </div>
        <h1 class="text-3xl font-extralight">Halo Selamat Datang</h1>
        <h1 class="text-md">Senang Hati Bersama Qur'anFhrull</h1>
        <h1 class="text-sm">Terimakasih</h1>
      </div>

      <!-- massage -->
      <div @click="isOpen" class="flex fixed bottom-5 z-50">
        <div class="p-4 rounded-full flex justify-center items-center bg-green-400">
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" class="size-6 text-white">
            <path fill-rule="evenodd"
              d="M4.25 2A2.25 2.25 0 0 0 2 4.25v11.5A2.25 2.25 0 0 0 4.25 18h11.5A2.25 2.25 0 0 0 18 15.75V4.25A2.25 2.25 0 0 0 15.75 2H4.25ZM6 13.25V3.5h8v9.75a.75.75 0 0 1-1.064.681L10 12.576l-2.936 1.355A.75.75 0 0 1 6 13.25Z"
              clip-rule="evenodd" />
          </svg>
        </div>
      </div>

      <!-- api mobile -->
      <div v-if="openSurat" class="bottom-0 mb-9 w-full right-0 px-8 py-4 bg-white absolute">
        <div class="flex flex-col mb-2">
          <div class="flex justify-between items-center mb-2">

            <svg @click="closeApi" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor"
              class="size-5">
              <path fill-rule="evenodd"
                d="M17 10a.75.75 0 0 1-.75.75H5.612l4.158 3.96a.75.75 0 1 1-1.04 1.08l-5.5-5.25a.75.75 0 0 1 0-1.08l5.5-5.25a.75.75 0 1 1 1.04 1.08L5.612 9.25H16.25A.75.75 0 0 1 17 10Z"
                clip-rule="evenodd" />
            </svg>

            <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5"
              stroke="currentColor" class="size-6">
              <path stroke-linecap="round" stroke-linejoin="round"
                d="M17.593 3.322c1.1.128 1.907 1.077 1.907 2.185V21L12 17.25 4.5 21V5.507c0-1.108.806-2.057 1.907-2.185a48.507 48.507 0 0 1 11.186 0Z" />
            </svg>
          </div>

          <div class="flex gap-3 w-full justify-between px-5 items-center bg-gray-800  py-2 rounded-3xl">
            <input class="h-6 placeholder:text-gray-400 w-full placeholder:text-sm" type="text"
              placeholder="Cari Surat...">
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" class="size-5">
              <path fill-rule="evenodd"
                d="M9 3.5a5.5 5.5 0 1 0 0 11 5.5 5.5 0 0 0 0-11ZM2 9a7 7 0 1 1 12.452 4.391l3.328 3.329a.75.75 0 1 1-1.06 1.06l-3.329-3.328A7 7 0 0 1 2 9Z"
                clip-rule="evenodd" />
            </svg>
          </div>
        </div>

        <div class="w-full overflow-y-auto h-140  py-2 rounded-t-2xl">
          <div v-for="item in saveData" :key="item.nomor"
            class="shadow-md mb-2 px-2 py-3 hover:bg-green-700 hover:text-white cursor-pointer rounded-2xl">
            <div class="">
              <div class="flex gap-0.5">
                <span class="font-bold">{{ convertToArabic(item.nomor) }}.</span>
                <span class="font-bold">{{ item.namaLatin }}</span>
              </div>
              <div class="flex justify-between w-full">
                <span>{{ item.nama }}</span>
                <span>{{ item.jumlahAyat }} Ayat</span>
              </div>
            </div>
          </div>
        </div>
      </div>
      <!-- api mobile end -->

    </div>
    <!-- mobile end -->

    <!-- footer -->
    <div class="flex bottom-0 py-2 justify-center items-center fixed w-full bg-white">
      <p>Copyright 2025</p>
    </div>
  </div>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import axios from 'axios'

const saveData = ref([])
const saveData1 = ref([])
const openSurat = ref(false)
const menuOpen = ref(false)
const searchMenu = ref(false)
const dark = ref(false)

async function getApi() {
  const response = await axios.get('https://equran.id/api/v2/surat')
  saveData.value = response.data.data
}

async function urutApi(nomor) {
  const response = await axios.get(`https://equran.id/api/v2/surat/${nomor}`)
  saveData1.value = response.data.data
}

function convertToArabic(number) {
  return number.toString().replace(/\d/g, d => '٠١٢٣٤٥٦٧٨٩'[d]);
}

function isOpen() {
  openSurat.value = true
}

function closeApi() {
  openSurat.value = false
}

function openHamb() {
  menuOpen.value = true
}

function closeHamb() {
  menuOpen.value = false
}

function openSear() {
  searchMenu.value = !searchMenu.value
}

// function openSear() {
//   searchMenu.value = false
// }

onMounted(() => {
  getApi()
})
</script>

<!-- <template>
  <button @click="btnClick">Count:</button>
  <p>{{ num }}</p>
  <input v-model="name" placeholder="Nama kamu" />
  <p>Hai, {{ name }}</p>
</template>

<script setup>
import { ref, watch, onMounted  } from 'vue';

const num = ref(0)
const name = ref('')

const btnClick = () => num.value++

onMounted(() => {
  const save = localStorage.getItem('num')
  if (save) num.value = save
})

watch(num, (newNUm) => {
  localStorage.setItem('num', newNUm)
})

onMounted(() => {
  const saved = localStorage.getItem('name')
  if (saved) name.value = saved
})

watch(name, (newName) => {
  localStorage.setItem('name', newName)
})

const barang = 'Ini Laptop'
const krimbarang = (barang) => {
  console.log(`Ini adalah ${barang}`)
}
krimbarang(barang)
</script> -->