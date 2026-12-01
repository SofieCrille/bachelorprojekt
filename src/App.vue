<script setup>
import { onMounted } from 'vue'
import { addDoc, collection } from 'firebase/firestore'
import { db } from './firebase'

onMounted(async () => {
  const doc = await addDoc(collection(db, 'test'), { hej: 'verden' })
  console.log('Gemt med id:', doc.id)
})
</script>

<template>
  <RouterView />
</template>

<style scoped></style>
