<template>
    <section class="about-page">
        <div class="about-header">
            <h1>Tentang Infovercity</h1>
            <div class="header-decoration"></div>
        </div>

        <div class="about-content">
            <div class="intro-card">
                <div class="icon-wrapper">
                    <span class="icon">🎓</span>
                </div>
                <h2>Portal Acara Kampus Terpadu</h2>
                <p class="lead">
                    Infovercity adalah portal yang menyediakan informasi lengkap tentang berbagai acara kampus 
                    seperti seminar, workshop, magang, dan kegiatan lainnya dalam satu platform yang mudah diakses.
                </p>
            </div>

            <div class="features-grid">
                <div class="feature-card">
                    <div class="feature-icon">🔍</div>
                    <h3>Mudah Dicari</h3>
                    <p>Temukan acara yang sesuai dengan minat Anda menggunakan fitur pencarian dan filter yang intuitif.</p>
                </div>

                <div class="feature-card">
                    <div class="feature-icon">📱</div>
                    <h3>Akses Cepat</h3>
                    <p>Tidak perlu registrasi atau login. Akses informasi acara langsung kapan saja, di mana saja.</p>
                </div>

                <div class="feature-card">
                    <div class="feature-icon">🎯</div>
                    <h3>Informasi Lengkap</h3>
                    <p>Detail acara yang komprehensif termasuk waktu, tempat, penyelenggara, dan deskripsi lengkap.</p>
                </div>

                <div class="feature-card">
                    <div class="feature-icon">✨</div>
                    <h3>Tampilan Modern</h3>
                    <p>Interface yang bersih, modern, dan user-friendly untuk pengalaman browsing yang menyenangkan.</p>
                </div>
            </div>

            <div class="mission-card">
                <h2>Misi Kami</h2>
                <p>
                    Fokus utama Infovercity adalah memberikan <strong>pengalaman pengguna yang optimal</strong> 
                    dalam mencari dan mengeksplorasi acara kampus. Kami percaya bahwa informasi yang baik harus 
                    mudah diakses oleh semua mahasiswa tanpa hambatan teknis yang rumit.
                </p>
                <p>
                    Platform ini dirancang dengan prinsip <strong>simplicity first</strong> — memberikan value 
                    maksimal dengan kompleksitas minimal untuk pengguna.
                </p>
            </div>

            <div class="cta-card">
                <h3>Mulai Jelajahi Acara</h3>
                <p>Temukan berbagai acara menarik yang sesuai dengan minat dan kebutuhan Anda</p>
                <router-link to="/events" class="cta-button">
                    Lihat Semua Acara →
                </router-link>
            </div>
        </div>
    </section>
</template>

<script setup>
</script>

<style scoped>
.about-page {
    max-width: 1000px;
    margin: 0 auto;
    padding: 24px;
}

/* Header */
.about-header {
    text-align: center;
    margin-bottom: 48px;
    padding-top: 20px;
}

.about-header h1 {
    font-size: 3rem;
    font-weight: 800;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    margin: 0 0 16px 0;
}

.header-decoration {
    width: 80px;
    height: 5px;
    background: linear-gradient(90deg, #667eea, #764ba2);
    margin: 0 auto;
    border-radius: 3px;
}

/* Content */
.about-content {
    display: flex;
    flex-direction: column;
    gap: 32px;
}

/* Intro Card */
.intro-card {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    padding: 48px;
    border-radius: 16px;
    text-align: center;
    box-shadow: 0 10px 30px rgba(102, 126, 234, 0.3);
}

.icon-wrapper {
    margin-bottom: 20px;
}

.icon-wrapper .icon {
    font-size: 4rem;
    display: inline-block;
    animation: float 3s ease-in-out infinite;
}

@keyframes float {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-10px); }
}

.intro-card h2 {
    font-size: 2rem;
    font-weight: 700;
    margin: 0 0 16px 0;
}

.intro-card .lead {
    font-size: 1.15rem;
    line-height: 1.8;
    margin: 0;
    opacity: 0.95;
}

/* Features Grid */
.features-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: 20px;
    margin: 20px 0;
}

.feature-card {
    background: white;
    border: 2px solid #e2e8f0;
    border-radius: 12px;
    padding: 28px;
    text-align: center;
    transition: all 0.3s ease;
}

.feature-card:hover {
    border-color: #667eea;
    box-shadow: 0 8px 20px rgba(102, 126, 234, 0.2);
    transform: translateY(-4px);
}

.feature-icon {
    font-size: 3rem;
    margin-bottom: 16px;
}

.feature-card h3 {
    font-size: 1.25rem;
    font-weight: 700;
    color: #2d3748;
    margin: 0 0 12px 0;
}

.feature-card p {
    font-size: 0.95rem;
    line-height: 1.6;
    color: #718096;
    margin: 0;
}

/* Mission Card */
.mission-card {
    background: linear-gradient(135deg, rgba(102, 126, 234, 0.08), rgba(118, 75, 162, 0.08));
    border: 2px solid #e2e8f0;
    border-radius: 16px;
    padding: 40px;
}

.mission-card h2 {
    font-size: 1.75rem;
    font-weight: 700;
    color: #2d3748;
    margin: 0 0 20px 0;
    position: relative;
    padding-bottom: 12px;
}

.mission-card h2::after {
    content: '';
    position: absolute;
    bottom: 0;
    left: 0;
    width: 60px;
    height: 4px;
    background: linear-gradient(90deg, #667eea, #764ba2);
    border-radius: 2px;
}

.mission-card p {
    font-size: 1.05rem;
    line-height: 1.8;
    color: #4a5568;
    margin: 0 0 16px 0;
}

.mission-card p:last-child {
    margin-bottom: 0;
}

.mission-card strong {
    color: #667eea;
    font-weight: 600;
}

/* CTA Card */
.cta-card {
    background: white;
    border: 3px solid #667eea;
    border-radius: 16px;
    padding: 40px;
    text-align: center;
    margin-top: 20px;
}

.cta-card h3 {
    font-size: 1.75rem;
    font-weight: 700;
    color: #2d3748;
    margin: 0 0 12px 0;
}

.cta-card p {
    font-size: 1.05rem;
    color: #718096;
    margin: 0 0 24px 0;
}

.cta-button {
    display: inline-block;
    padding: 16px 40px;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    font-weight: 600;
    font-size: 1.1rem;
    text-decoration: none;
    border-radius: 10px;
    transition: all 0.3s ease;
    box-shadow: 0 6px 20px rgba(102, 126, 234, 0.4);
}

.cta-button:hover {
    transform: translateY(-3px);
    box-shadow: 0 10px 30px rgba(102, 126, 234, 0.5);
}

.cta-button:active {
    transform: translateY(-1px);
}

/* Responsive */
@media (max-width: 768px) {
    .about-page {
        padding: 16px;
    }

    .about-header h1 {
        font-size: 2.25rem;
    }

    .intro-card {
        padding: 32px 24px;
    }

    .intro-card h2 {
        font-size: 1.5rem;
    }

    .intro-card .lead {
        font-size: 1rem;
    }

    .features-grid {
        grid-template-columns: 1fr;
        gap: 16px;
    }

    .mission-card {
        padding: 28px 20px;
    }

    .mission-card h2 {
        font-size: 1.5rem;
    }

    .cta-card {
        padding: 32px 20px;
    }

    .cta-card h3 {
        font-size: 1.5rem;
    }
}

@media (max-width: 480px) {
    .about-header h1 {
        font-size: 1.875rem;
    }

    .icon-wrapper .icon {
        font-size: 3rem;
    }

    .intro-card h2 {
        font-size: 1.35rem;
    }

    .feature-icon {
        font-size: 2.5rem;
    }

    .cta-button {
        width: 100%;
        padding: 14px 24px;
    }
}
</style>