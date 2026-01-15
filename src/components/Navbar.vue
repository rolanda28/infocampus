<template>
  <nav class="navbar">
    <div class="navbar-container">
      <router-link to="/" class="brand">
        <span class="brand-icon">🎓</span>
        <span class="brand-text">Infovercity</span>
      </router-link>
      
      <button class="mobile-toggle" @click="toggleMenu" aria-label="Toggle menu">
        <span class="hamburger" :class="{ active: isMenuOpen }"></span>
      </button>

      <ul class="menu" :class="{ open: isMenuOpen }">
        <li><router-link to="/" @click="closeMenu">Beranda</router-link></li>
        <li><router-link to="/events" @click="closeMenu">Acara</router-link></li>
        <li><router-link to="/about" @click="closeMenu">Tentang</router-link></li>
      </ul>
    </div>
  </nav>
</template>

<script setup>
import { ref } from 'vue'

const isMenuOpen = ref(false)

function toggleMenu() {
  isMenuOpen.value = !isMenuOpen.value
}

function closeMenu() {
  isMenuOpen.value = false
}
</script>

<style scoped>
.navbar {
  background: white;
  box-shadow: 0 2px 12px rgba(102, 126, 234, 0.1);
  position: sticky;
  top: 0;
  z-index: 100;
  backdrop-filter: blur(10px);
  border-bottom: 2px solid rgba(102, 126, 234, 0.1);
}

.navbar-container {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 24px;
}

/* Brand */
.brand {
  display: flex;
  align-items: center;
  gap: 10px;
  font-weight: 800;
  font-size: 1.5rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  text-decoration: none;
  transition: all 0.3s ease;
}

.brand:hover {
  transform: scale(1.05);
}

.brand-icon {
  font-size: 1.75rem;
  filter: grayscale(0);
  transition: transform 0.3s ease;
}

.brand:hover .brand-icon {
  transform: rotate(-10deg) scale(1.1);
}

.brand-text {
  letter-spacing: -0.5px;
}

/* Mobile Toggle */
.mobile-toggle {
  display: none;
  background: none;
  border: none;
  cursor: pointer;
  padding: 8px;
  z-index: 101;
}

.hamburger {
  display: block;
  width: 28px;
  height: 3px;
  background: linear-gradient(90deg, #667eea, #764ba2);
  border-radius: 3px;
  position: relative;
  transition: all 0.3s ease;
}

.hamburger::before,
.hamburger::after {
  content: '';
  position: absolute;
  width: 28px;
  height: 3px;
  background: linear-gradient(90deg, #667eea, #764ba2);
  border-radius: 3px;
  transition: all 0.3s ease;
}

.hamburger::before {
  top: -8px;
}

.hamburger::after {
  bottom: -8px;
}

.hamburger.active {
  background: transparent;
}

.hamburger.active::before {
  transform: rotate(45deg);
  top: 0;
}

.hamburger.active::after {
  transform: rotate(-45deg);
  bottom: 0;
}

/* Menu */
.menu {
  list-style: none;
  display: flex;
  gap: 8px;
  margin: 0;
  padding: 0;
  align-items: center;
}

.menu li {
  position: relative;
}

.menu a {
  display: block;
  padding: 10px 20px;
  text-decoration: none;
  color: #4a5568;
  font-weight: 600;
  font-size: 1rem;
  border-radius: 8px;
  transition: all 0.3s ease;
  position: relative;
}

.menu a::before {
  content: '';
  position: absolute;
  bottom: 8px;
  left: 20px;
  right: 20px;
  height: 2px;
  background: linear-gradient(90deg, #667eea, #764ba2);
  transform: scaleX(0);
  transition: transform 0.3s ease;
}

.menu a:hover {
  color: #667eea;
  background: rgba(102, 126, 234, 0.1);
}

.menu a:hover::before {
  transform: scaleX(1);
}

.menu a.router-link-active {
  color: white;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.3);
}

.menu a.router-link-active::before {
  display: none;
}

/* Responsive */
@media (max-width: 768px) {
  .navbar-container {
    padding: 12px 16px;
  }

  .mobile-toggle {
    display: block;
  }

  .menu {
    position: fixed;
    top: 0;
    right: -100%;
    width: 280px;
    height: 100vh;
    background: white;
    flex-direction: column;
    padding: 80px 24px 24px;
    gap: 0;
    box-shadow: -4px 0 20px rgba(0, 0, 0, 0.1);
    transition: right 0.3s ease;
    align-items: stretch;
  }

  .menu.open {
    right: 0;
  }

  .menu li {
    width: 100%;
    border-bottom: 1px solid #e2e8f0;
  }

  .menu li:last-child {
    border-bottom: none;
  }

  .menu a {
    padding: 16px 20px;
    width: 100%;
    border-radius: 0;
  }

  .menu a::before {
    left: 0;
    right: 0;
    bottom: 0;
    height: 3px;
  }

  .brand {
    font-size: 1.35rem;
  }

  .brand-icon {
    font-size: 1.5rem;
  }
}

@media (max-width: 480px) {
  .brand-text {
    font-size: 1.25rem;
  }

  .menu {
    width: 260px;
  }
}

/* Overlay for mobile */
@media (max-width: 768px) {
  .menu.open::before {
    content: '';
    position: fixed;
    top: 0;
    left: 0;
    right: 280px;
    bottom: 0;
    background: rgba(0, 0, 0, 0.5);
    z-index: -1;
  }
}
</style>