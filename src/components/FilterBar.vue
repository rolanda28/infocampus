<template>
    <div class="filters">
        <select v-model="selected" @change="onChange">
            <option value="">Semua Kategori</option>
            <option v-for="c in categories" :key="c" :value="c">{{ c }}</option>
        </select>
    </div>
</template>


<script setup>
import { ref, defineProps, defineEmits, computed } from 'vue'
const props = defineProps({ categories: Array })
const emit = defineEmits(['filter'])
const selected = ref('')
function onChange() { emit('filter', selected.value) }
</script>


<style scoped>
.filters select {
    padding: 8px 10px;
    border-radius: 8px;
    border: 1px solid #e5e7eb
}
</style>