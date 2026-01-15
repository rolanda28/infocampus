<template>
    <section>
        <header class="hero">
            <h1>Infovercity — Portal Acara Kampus</h1>
            <p>Temukan seminar, workshop, magang, dan kegiatan kampus lainnya di satu tempat.</p>
        </header>

        <section class="section">
            <h2>Acara Terbaru</h2>
            <div class="grid">
                <EventCard v-for="e in latest" :key="e.id" :event="e" />
            </div>
            <div class="view-all">
                <router-link to="/events">Lihat semua acara →</router-link>
            </div>
        </section>
    </section>
</template>

<script setup>
import events from '../data/events.json'
import EventCard from '../components/EventCard.vue'

const latest = events.slice(0, 3)
</script>

<style scoped>
/* Hero Section */
.hero {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    padding: 80px 24px;
    text-align: center;
    border-radius: 16px;
    margin-bottom: 48px;
    box-shadow: 0 10px 30px rgba(102, 126, 234, 0.3);
    position: relative;
    overflow: hidden;
}

.hero::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23ffffff' fill-opacity='0.1'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
    opacity: 0.4;
}

.hero h1 {
    font-size: 2.5rem;
    font-weight: 800;
    margin: 0 0 16px 0;
    position: relative;
    z-index: 1;
    text-shadow: 0 2px 10px rgba(0, 0, 0, 0.2);
}

.hero p {
    font-size: 1.25rem;
    margin: 0;
    opacity: 0.95;
    max-width: 600px;
    margin: 0 auto;
    position: relative;
    z-index: 1;
    line-height: 1.6;
}

/* Section */
.section {
    padding: 0 24px 48px;
    max-width: 1200px;
    margin: 0 auto;
}

.section h2 {
    font-size: 2rem;
    font-weight: 700;
    color: #2d3748;
    margin: 0 0 32px 0;
    position: relative;
    padding-bottom: 12px;
}

.section h2::after {
    content: '';
    position: absolute;
    bottom: 0;
    left: 0;
    width: 60px;
    height: 4px;
    background: linear-gradient(90deg, #667eea, #764ba2);
    border-radius: 2px;
}

/* Grid */
.grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 24px;
}

/* View All Link */
.view-all {
    margin-top: 24px;
    text-align: center;
}

.view-all a {
    display: inline-block;
    color: #667eea;
    font-weight: 600;
    font-size: 1.1rem;
    text-decoration: none;
    padding: 12px 24px;
    border-radius: 8px;
    transition: all 0.3s ease;
    background: rgba(102, 126, 234, 0.1);
}

.view-all a:hover {
    background: rgba(102, 126, 234, 0.2);
    transform: translateX(4px);
    color: #5568d3;
}

/* Responsive */
@media (max-width: 768px) {
    .hero {
        padding: 60px 20px;
        margin-bottom: 32px;
    }

    .hero h1 {
        font-size: 1.75rem;
    }

    .hero p {
        font-size: 1rem;
    }

    .section {
        padding: 0 16px 32px;
    }

    .section h2 {
        font-size: 1.5rem;
        margin-bottom: 24px;
    }

    .grid {
        grid-template-columns: 1fr;
        gap: 16px;
    }
}

@media (max-width: 480px) {
    .hero h1 {
        font-size: 1.5rem;
    }

    .hero p {
        font-size: 0.95rem;
    }
}
</style>