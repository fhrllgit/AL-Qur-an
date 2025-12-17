<template>
  <RouterView/>
</template>

<!-- <template>
    <div class="flex">
        <div class="flex-1">
          <span>{{ saveData1.namaLatin }}</span>
        </div>
    </div>
    <div class="flex-1" v-for="item in saveData" :key="item.nomor">
      <span>{{ item.nama }}</span>
      <span>{{ item.nomor }}</span>
      <button @click="urutApi(item.nomor)">click</button>
    </div>
</template>

<script setup>
import { onMounted, ref, triggerRef } from 'vue'
import axios from 'axios'

const saveData = ref([])
const saveData1 = ref([])
// const isopen = ref(false)
 
async function getApi() {
  const response = await axios.get(`https://equran.id/api/v2/surat`)
  saveData.value = response.data.data
}

async function urutApi(nomor) {
  const response = await axios.get(`https://equran.id/api/v2/surat/${nomor}`)
  saveData1.value = response.data.data
  console.log('Surat diklik:', response.data.data)
}

onMounted(() => {
  getApi()
})
</script>

 -->
