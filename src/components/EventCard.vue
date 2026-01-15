<template>
    <article class="event-card">
        <div class="poster" v-if="event.poster">
            <img :src="event.poster" :alt="event.title" />
        </div>
        <div class="content">
            <h3>{{ event.title }}</h3>
            <p class="meta">{{ formatDate(event.date) }} • {{ event.location }}</p>
            <p class="desc">{{ event.description }}</p>
            <router-link :to="`/events/${event.id}`" class="detail-link">Lihat detail</router-link>
        </div>
    </article>
</template>


<script setup>
import { defineProps } from 'vue'
const props = defineProps({ event: Object })


function formatDate(d) {
    try { return new Date(d).toLocaleDateString('id-ID', { day: 'numeric', month: 'short', year: 'numeric' }) }
    catch { return d }
}
</script>


<style scoped>
.event-card {
    display: flex;
    gap: 16px;
    background: white;
    padding: 14px;
    border-radius: 12px;
    box-shadow: 0 6px 18px rgba(13, 20, 30, 0.06)
}

.poster img {
    width: 160px;
    height: 100px;
    object-fit: cover;
    border-radius: 8px
}

.content h3 {
    margin: 0 0 6px
}

.meta {
    color: #6b7280;
    font-size: 13px;
    margin: 0 0 8px
}

.desc {
    margin: 0 0 10px;
    color: #374151
}

.detail-link {
    font-weight: 600;
    font-size: 13px
}
</style>