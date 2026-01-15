<template>
    <div class="searchbar">
        <input v-model="q" @input="onInput" placeholder="Cari acara, kategori, lokasi..." />
    </div>
</template>


<script setup>
import { ref, defineEmits } from 'vue'
const q = ref('')
const emit = defineEmits(['search'])
function onInput() { emit('search', q.value) }
</script>


<style scoped>
.searchbar input {
    width: 100%;
    padding: 10px 12px;
    border-radius: 8px;
    border: 1px solid #e5e7eb
}
</style>