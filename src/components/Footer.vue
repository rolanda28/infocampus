<template>
    <footer class="footer">
        <div class="footer-container">
            <div class="footer-content">
                <div class="footer-brand">
                    <h3>
                        <span class="brand-icon">🎓</span>
                        Infovercity
                    </h3>
                    <p>Portal informasi acara kampus terlengkap untuk mahasiswa Indonesia</p>
                </div>

                <div class="footer-links">
                    <div class="link-group">
                        <h4>Navigasi</h4>
                        <ul>
                            <li><router-link to="/">Beranda</router-link></li>
                            <li><router-link to="/events">Semua Acara</router-link></li>
                            <li><router-link to="/about">Tentang Kami</router-link></li>
                        </ul>
                    </div>

                    <div class="link-group">
                        <h4>Kategori</h4>
                        <ul>
                            <li><a href="/events">Seminar</a></li>
                            <li><a href="/events">Workshop</a></li>
                            <li><a href="/events">Magang</a></li>
                            <li><a href="/events">Kompetisi</a></li>
                        </ul>
                    </div>

                    <div class="link-group">
                        <h4>Kontak</h4>
                        <ul>
                            <li><a href="mailto:info@infovercity.com">info@infovercity.com</a></li>
                            <li><a href="#">Media Sosial</a></li>
                            <li><a href="#">FAQ</a></li>
                        </ul>
                    </div>
                </div>
            </div>

            <div class="footer-divider"></div>

            <div class="footer-bottom">
                <p class="copyright">© {{ year }} Infovercity. All rights reserved.</p>
                <div class="footer-tags">
                    <span class="tag">Made with ❤️</span>
                    <span class="tag">for Students</span>
                </div>
            </div>
        </div>
    </footer>
</template>

<script setup>
const year = new Date().getFullYear()
</script>

<style scoped>
.footer {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    margin-top: 60px;
    padding: 48px 0 24px;
    position: relative;
}

.footer::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23ffffff' fill-opacity='0.05'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
    opacity: 0.4;
    pointer-events: none;
}

.footer-container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 24px;
    position: relative;
    z-index: 1;
}

/* Footer Content */
.footer-content {
    display: grid;
    grid-template-columns: 1.5fr 2fr;
    gap: 48px;
    margin-bottom: 40px;
}

/* Footer Brand */
.footer-brand h3 {
    font-size: 1.75rem;
    font-weight: 800;
    margin: 0 0 12px 0;
    display: flex;
    align-items: center;
    gap: 10px;
}

.brand-icon {
    font-size: 2rem;
}

.footer-brand p {
    font-size: 1rem;
    line-height: 1.6;
    margin: 0;
    opacity: 0.9;
    max-width: 320px;
}

/* Footer Links */
.footer-links {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 32px;
}

.link-group h4 {
    font-size: 1.1rem;
    font-weight: 700;
    margin: 0 0 16px 0;
    opacity: 0.95;
}

.link-group ul {
    list-style: none;
    padding: 0;
    margin: 0;
}

.link-group li {
    margin-bottom: 10px;
}

.link-group a {
    color: white;
    text-decoration: none;
    font-size: 0.95rem;
    opacity: 0.85;
    transition: all 0.2s ease;
    display: inline-block;
}

.link-group a:hover {
    opacity: 1;
    transform: translateX(4px);
    text-decoration: underline;
}

/* Footer Divider */
.footer-divider {
    height: 2px;
    background: rgba(255, 255, 255, 0.2);
    margin: 32px 0;
    border-radius: 2px;
}

/* Footer Bottom */
.footer-bottom {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 16px;
}

.copyright {
    font-size: 0.95rem;
    margin: 0;
    opacity: 0.85;
}

.footer-tags {
    display: flex;
    gap: 12px;
    flex-wrap: wrap;
}

.tag {
    background: rgba(255, 255, 255, 0.2);
    padding: 6px 14px;
    border-radius: 20px;
    font-size: 0.85rem;
    font-weight: 600;
    backdrop-filter: blur(10px);
}

/* Responsive */
@media (max-width: 968px) {
    .footer-content {
        grid-template-columns: 1fr;
        gap: 36px;
    }

    .footer-links {
        grid-template-columns: repeat(2, 1fr);
        gap: 28px;
    }
}

@media (max-width: 768px) {
    .footer {
        padding: 40px 0 20px;
        margin-top: 48px;
    }

    .footer-container {
        padding: 0 16px;
    }

    .footer-content {
        gap: 32px;
    }

    .footer-links {
        grid-template-columns: 1fr;
        gap: 24px;
    }

    .footer-brand h3 {
        font-size: 1.5rem;
    }

    .footer-brand p {
        font-size: 0.95rem;
    }

    .footer-bottom {
        flex-direction: column;
        text-align: center;
        gap: 12px;
    }

    .footer-tags {
        justify-content: center;
    }
}

@media (max-width: 480px) {
    .footer {
        padding: 32px 0 16px;
    }

    .footer-brand h3 {
        font-size: 1.35rem;
    }

    .brand-icon {
        font-size: 1.75rem;
    }

    .link-group h4 {
        font-size: 1rem;
    }

    .link-group a {
        font-size: 0.9rem;
    }

    .copyright {
        font-size: 0.875rem;
    }

    .tag {
        font-size: 0.8rem;
        padding: 5px 12px;
    }
}
</style>