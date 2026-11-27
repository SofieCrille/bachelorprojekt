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
  <h1>You did it!</h1>
  <p>
    Visit <a href="https://vuejs.org/" target="_blank" rel="noopener">vuejs.org</a> to read the
    documentation
  </p>
</template>

<style scoped></style>
