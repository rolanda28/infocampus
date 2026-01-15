<template>
    <section v-if="event" class="event-detail">
        <div class="breadcrumb">
            <router-link to="/">Home</router-link>
            <span class="separator">›</span>
            <router-link to="/events">Acara</router-link>
            <span class="separator">›</span>
            <span class="current">{{ event.title }}</span>
        </div>

        <div class="event-header">
            <div class="category-badge">{{ event.category }}</div>
            <h1>{{ event.title }}</h1>
            
            <div class="meta-info">
                <div class="meta-item">
                    <span class="icon">📅</span>
                    <span>{{ formatDate(event.date) }}</span>
                </div>
                <div class="meta-item">
                    <span class="icon">🕐</span>
                    <span>{{ event.time }}</span>
                </div>
                <div class="meta-item">
                    <span class="icon">📍</span>
                    <span>{{ event.location }}</span>
                </div>
            </div>
        </div>

        <div class="event-content">
            <div class="info-card organizer-card">
                <h3>Penyelenggara</h3>
                <p class="organizer-name">{{ event.organizer }}</p>
            </div>

            <div class="info-card description-card">
                <h3>Deskripsi Acara</h3>
                <div class="desc">{{ event.description }}</div>
            </div>

            <div v-if="event.requirements" class="info-card requirements-card">
                <h3>Persyaratan</h3>
                <p>{{ event.requirements }}</p>
            </div>
        </div>

        <div class="back-link">
            <router-link to="/events">
                <span class="arrow">←</span>
                Kembali ke daftar acara
            </router-link>
        </div>
    </section>

    <div v-else class="not-found">
        <div class="not-found-icon">❌</div>
        <h2>Acara Tidak Ditemukan</h2>
        <p>Maaf, acara yang Anda cari tidak tersedia.</p>
        <router-link to="/events" class="btn-back">Lihat Semua Acara</router-link>
    </div>
</template>

<script setup>
import { computed } from 'vue'
import events from '../data/events.json'
import { useRoute } from 'vue-router'
const route = useRoute()

const event = computed(() => events.find(e => e.id === route.params.id))

function formatDate(d) {
    try { return new Date(d).toLocaleDateString('id-ID', { day: 'numeric', month: 'long', year: 'numeric' }) }
    catch { return d }
}
</script>

<style scoped>
.event-detail {
    max-width: 900px;
    margin: 0 auto;
    padding: 24px;
}

/* Breadcrumb */
.breadcrumb {
    display: flex;
    align-items: center;
    gap: 8px;
    margin-bottom: 32px;
    font-size: 0.9rem;
    flex-wrap: wrap;
}

.breadcrumb a {
    color: #667eea;
    text-decoration: none;
    transition: color 0.2s;
}

.breadcrumb a:hover {
    color: #5568d3;
    text-decoration: underline;
}

.breadcrumb .separator {
    color: #cbd5e0;
}

.breadcrumb .current {
    color: #718096;
    font-weight: 500;
}

/* Event Header */
.event-header {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    padding: 40px;
    border-radius: 16px;
    margin-bottom: 32px;
    box-shadow: 0 10px 30px rgba(102, 126, 234, 0.3);
}

.category-badge {
    display: inline-block;
    background: rgba(255, 255, 255, 0.25);
    padding: 6px 16px;
    border-radius: 20px;
    font-size: 0.85rem;
    font-weight: 600;
    margin-bottom: 16px;
    backdrop-filter: blur(10px);
}

.event-header h1 {
    font-size: 2.5rem;
    font-weight: 800;
    margin: 0 0 24px 0;
    line-height: 1.2;
}

.meta-info {
    display: flex;
    flex-wrap: wrap;
    gap: 24px;
}

.meta-item {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 1rem;
    background: rgba(255, 255, 255, 0.15);
    padding: 8px 16px;
    border-radius: 8px;
    backdrop-filter: blur(10px);
}

.meta-item .icon {
    font-size: 1.2rem;
}

/* Event Content */
.event-content {
    display: flex;
    flex-direction: column;
    gap: 20px;
    margin-bottom: 32px;
}

.info-card {
    background: white;
    border: 2px solid #e2e8f0;
    border-radius: 12px;
    padding: 24px;
    transition: all 0.3s ease;
}

.info-card:hover {
    border-color: #667eea;
    box-shadow: 0 4px 12px rgba(102, 126, 234, 0.15);
    transform: translateY(-2px);
}

.info-card h3 {
    font-size: 1.25rem;
    font-weight: 700;
    color: #2d3748;
    margin: 0 0 12px 0;
    position: relative;
    padding-bottom: 8px;
}

.info-card h3::after {
    content: '';
    position: absolute;
    bottom: 0;
    left: 0;
    width: 40px;
    height: 3px;
    background: linear-gradient(90deg, #667eea, #764ba2);
    border-radius: 2px;
}

.organizer-name {
    font-size: 1.1rem;
    font-weight: 600;
    color: #667eea;
    margin: 0;
}

.desc {
    line-height: 1.8;
    color: #4a5568;
    font-size: 1rem;
    white-space: pre-wrap;
}

.requirements-card p {
    line-height: 1.8;
    color: #4a5568;
    margin: 0;
}

/* Back Link */
.back-link {
    margin-top: 40px;
    padding-top: 24px;
    border-top: 2px solid #e2e8f0;
}

.back-link a {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    color: #667eea;
    font-weight: 600;
    font-size: 1.05rem;
    text-decoration: none;
    padding: 12px 20px;
    border-radius: 8px;
    transition: all 0.3s ease;
    background: rgba(102, 126, 234, 0.1);
}

.back-link a:hover {
    background: rgba(102, 126, 234, 0.2);
    transform: translateX(-4px);
}

.back-link .arrow {
    font-size: 1.2rem;
    transition: transform 0.3s ease;
}

.back-link a:hover .arrow {
    transform: translateX(-4px);
}

/* Not Found */
.not-found {
    max-width: 600px;
    margin: 80px auto;
    padding: 60px 24px;
    text-align: center;
    background: linear-gradient(135deg, rgba(102, 126, 234, 0.05), rgba(118, 75, 162, 0.05));
    border-radius: 16px;
    border: 2px solid #e2e8f0;
}

.not-found-icon {
    font-size: 5rem;
    margin-bottom: 20px;
    opacity: 0.7;
}

.not-found h2 {
    font-size: 2rem;
    font-weight: 700;
    color: #2d3748;
    margin: 0 0 12px 0;
}

.not-found p {
    font-size: 1.1rem;
    color: #718096;
    margin: 0 0 32px 0;
}

.btn-back {
    display: inline-block;
    padding: 14px 32px;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    font-weight: 600;
    text-decoration: none;
    border-radius: 8px;
    transition: all 0.3s ease;
    box-shadow: 0 4px 12px rgba(102, 126, 234, 0.3);
}

.btn-back:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 16px rgba(102, 126, 234, 0.4);
}

/* Responsive */
@media (max-width: 768px) {
    .event-detail {
        padding: 16px;
    }

    .event-header {
        padding: 24px 20px;
    }

    .event-header h1 {
        font-size: 1.75rem;
    }

    .meta-info {
        flex-direction: column;
        gap: 12px;
    }

    .meta-item {
        width: 100%;
        justify-content: center;
    }

    .info-card {
        padding: 20px;
    }

    .breadcrumb {
        font-size: 0.85rem;
    }
}

@media (max-width: 480px) {
    .event-header h1 {
        font-size: 1.5rem;
    }

    .info-card h3 {
        font-size: 1.1rem;
    }

    .desc {
        font-size: 0.95rem;
    }

    .not-found {
        margin: 40px auto;
        padding: 40px 20px;
    }

    .not-found-icon {
        font-size: 4rem;
    }

    .not-found h2 {
        font-size: 1.5rem;
    }
}
</style>