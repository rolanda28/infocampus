<template>
    <section class="events-page">
        <div class="page-header">
            <h1>Semua Acara</h1>
            <p>Jelajahi berbagai acara kampus yang tersedia</p>
        </div>

        <div class="toolbar">
            <SearchBar @search="onSearch" />
            <FilterBar :categories="categories" @filter="onFilter" />
        </div>

        <div v-if="filtered.length === 0" class="empty-state">
            <div class="empty-icon">🔍</div>
            <h3>Tidak ada acara yang cocok</h3>
            <p>Coba ubah kata kunci pencarian atau filter kategori Anda</p>
        </div>

        <div v-else class="results-info">
            <span class="count">Menampilkan {{ paged.length }} dari {{ filtered.length }} acara</span>
        </div>

        <div class="list">
            <EventCard v-for="e in paged" :key="e.id" :event="e" />
        </div>

        <div v-if="filtered.length > perPage" class="pagination">
            <button 
                @click="page--" 
                :disabled="page === 1"
                class="page-btn"
            >
                ← Sebelumnya
            </button>
            <span class="page-info">Halaman {{ page }} dari {{ totalPages }}</span>
            <button 
                @click="page++" 
                :disabled="page >= totalPages"
                class="page-btn"
            >
                Selanjutnya →
            </button>
        </div>
    </section>
</template>

<script setup>
import { ref, computed } from 'vue'
import events from '../data/events.json'
import EventCard from '../components/EventCard.vue'
import SearchBar from '../components/SearchBar.vue'
import FilterBar from '../components/FilterBar.vue'

const q = ref('')
const activeCategory = ref('')
const page = ref(1)
const perPage = 12

const categories = [...new Set(events.map(e => e.category))]

function onSearch(val) { q.value = val; page.value = 1 }
function onFilter(cat) { activeCategory.value = cat; page.value = 1 }

const filtered = computed(() => {
    return events.filter(e => {
        const query = q.value.trim().toLowerCase()
        const matchQ = !query || [e.title, e.description, e.location, e.organizer, e.category].some(f => (f || '').toLowerCase().includes(query))
        const matchC = !activeCategory.value || e.category === activeCategory.value
        return matchQ && matchC
    })
})

const paged = computed(() => filtered.value.slice((page.value - 1) * perPage, page.value * perPage))

const totalPages = computed(() => Math.ceil(filtered.value.length / perPage))
</script>

<style scoped>
.events-page {
    max-width: 1200px;
    margin: 0 auto;
    padding: 24px;
}

/* Page Header */
.page-header {
    margin-bottom: 40px;
    text-align: center;
}

.page-header h1 {
    font-size: 2.5rem;
    font-weight: 800;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    margin: 0 0 12px 0;
}

.page-header p {
    font-size: 1.1rem;
    color: #718096;
    margin: 0;
}

/* Toolbar */
.toolbar {
    display: flex;
    gap: 12px;
    align-items: center;
    margin-bottom: 24px;
    flex-wrap: wrap;
}

/* Results Info */
.results-info {
    margin-bottom: 20px;
    padding: 12px 16px;
    background: linear-gradient(135deg, rgba(102, 126, 234, 0.1), rgba(118, 75, 162, 0.1));
    border-radius: 8px;
    border-left: 4px solid #667eea;
}

.results-info .count {
    font-weight: 600;
    color: #4c51bf;
    font-size: 0.95rem;
}

/* Empty State */
.empty-state {
    text-align: center;
    padding: 80px 20px;
    background: linear-gradient(135deg, rgba(102, 126, 234, 0.05), rgba(118, 75, 162, 0.05));
    border-radius: 16px;
    margin: 40px 0;
}

.empty-icon {
    font-size: 4rem;
    margin-bottom: 16px;
    opacity: 0.7;
}

.empty-state h3 {
    font-size: 1.5rem;
    font-weight: 700;
    color: #2d3748;
    margin: 0 0 8px 0;
}

.empty-state p {
    font-size: 1rem;
    color: #718096;
    margin: 0;
}

/* List */
.list {
    display: flex;
    flex-direction: column;
    gap: 16px;
    margin-bottom: 32px;
}

/* Pagination */
.pagination {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 20px;
    margin-top: 40px;
    padding: 20px;
}

.page-btn {
    padding: 12px 24px;
    font-size: 1rem;
    font-weight: 600;
    color: white;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    border: none;
    border-radius: 8px;
    cursor: pointer;
    transition: all 0.3s ease;
    box-shadow: 0 4px 12px rgba(102, 126, 234, 0.3);
}

.page-btn:hover:not(:disabled) {
    transform: translateY(-2px);
    box-shadow: 0 6px 16px rgba(102, 126, 234, 0.4);
}

.page-btn:active:not(:disabled) {
    transform: translateY(0);
}

.page-btn:disabled {
    background: #e2e8f0;
    color: #a0aec0;
    cursor: not-allowed;
    box-shadow: none;
}

.page-info {
    font-weight: 600;
    color: #4a5568;
    font-size: 1rem;
    min-width: 120px;
    text-align: center;
}

/* Responsive */
@media (max-width: 768px) {
    .events-page {
        padding: 16px;
    }

    .page-header h1 {
        font-size: 2rem;
    }

    .page-header p {
        font-size: 1rem;
    }

    .toolbar {
        flex-direction: column;
        align-items: stretch;
    }

    .pagination {
        flex-direction: column;
        gap: 12px;
    }

    .page-btn {
        width: 100%;
    }

    .page-info {
        order: -1;
    }
}

@media (max-width: 480px) {
    .page-header h1 {
        font-size: 1.75rem;
    }

    .empty-state {
        padding: 60px 16px;
    }

    .empty-icon {
        font-size: 3rem;
    }

    .empty-state h3 {
        font-size: 1.25rem;
    }
}
</style>