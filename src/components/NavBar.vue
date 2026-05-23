<template>
  <header class="navbar" :class="{ 'navbar--scrolled': isScrolled }">
    <div class="navbar__inner">
      <router-link to="/" class="navbar__logo">
        <img src="/logo.png" alt="康泰诺" class="navbar__logo-img" />
        <span class="navbar__logo-text">康泰诺医药</span>
      </router-link>

      <nav class="navbar__menu">
        <a
          v-for="item in menuItems"
          :key="item.key"
          :href="item.anchor"
          class="navbar__menu-item"
          @click.prevent="scrollTo(item.anchor)"
        >
          {{ item.label }}
        </a>
      </nav>

      <el-button type="primary" class="navbar__cta" @click="scrollTo('#contact')">
        联系我们
      </el-button>

      <button class="navbar__toggle" @click="mobileOpen = !mobileOpen">
        <span></span><span></span><span></span>
      </button>
    </div>

    <!-- Mobile menu -->
    <Transition name="mobile-menu">
      <div v-if="mobileOpen" class="navbar__mobile">
        <a
          v-for="item in menuItems"
          :key="item.key"
          :href="item.anchor"
          class="navbar__mobile-item"
          @click="mobileOpen = false; scrollTo(item.anchor)"
        >
          {{ item.label }}
        </a>
      </div>
    </Transition>
  </header>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const isScrolled = ref(false)
const mobileOpen = ref(false)

const menuItems = [
  { key: 'home', label: '首页', anchor: '#hero' },
  { key: 'services', label: '核心服务', anchor: '#services' },
  { key: 'products', label: '解决方案', anchor: '#products' },
  { key: 'about', label: '关于我们', anchor: '#about' },
  { key: 'contact', label: '联系我们', anchor: '#contact' }
]

function scrollTo(anchor) {
  const el = document.querySelector(anchor)
  if (el) {
    el.scrollIntoView({ behavior: 'smooth' })
  }
}

function onScroll() {
  isScrolled.value = window.scrollY > 60
}

onMounted(() => window.addEventListener('scroll', onScroll))
onUnmounted(() => window.removeEventListener('scroll', onScroll))
</script>

<style scoped>
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  padding: 16px 0;
  transition: all 0.3s ease;
  background: transparent;
}

.navbar--scrolled {
  background: rgba(10, 10, 15, 0.92);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  padding: 10px 0;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}

.navbar__inner {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 24px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.navbar__logo {
  display: flex;
  align-items: center;
  gap: 12px;
}

.navbar__logo-img {
  height: 40px;
  width: auto;
}

.navbar__logo-text {
  font-size: 18px;
  font-weight: 700;
  color: #ffffff;
  letter-spacing: 1px;
}

.navbar__menu {
  display: flex;
  align-items: center;
  gap: 32px;
}

.navbar__menu-item {
  font-size: 15px;
  color: #a0a0b8;
  cursor: pointer;
  transition: color 0.3s ease;
  position: relative;
}

.navbar__menu-item::after {
  content: '';
  position: absolute;
  bottom: -4px;
  left: 0;
  width: 0;
  height: 2px;
  background: linear-gradient(90deg, #00d4ff, #7b61ff);
  transition: width 0.3s ease;
}

.navbar__menu-item:hover {
  color: #ffffff;
}

.navbar__menu-item:hover::after {
  width: 100%;
}

.navbar__cta {
  background: linear-gradient(135deg, #00d4ff, #7b61ff) !important;
  border: none !important;
  border-radius: 8px !important;
  padding: 10px 24px !important;
  font-size: 14px !important;
  font-weight: 600 !important;
  transition: all 0.3s ease !important;
}

.navbar__cta:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 20px rgba(0, 212, 255, 0.3) !important;
}

.navbar__toggle {
  display: none;
  flex-direction: column;
  gap: 5px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 4px;
}

.navbar__toggle span {
  display: block;
  width: 24px;
  height: 2px;
  background: #ffffff;
  border-radius: 2px;
  transition: all 0.3s ease;
}

/* Mobile menu */
.navbar__mobile {
  position: fixed;
  top: 72px;
  left: 0;
  right: 0;
  background: rgba(10, 10, 15, 0.98);
  backdrop-filter: blur(20px);
  padding: 16px 24px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}

.navbar__mobile-item {
  display: block;
  padding: 14px 0;
  font-size: 16px;
  color: #a0a0b8;
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}

.navbar__mobile-item:last-child {
  border-bottom: none;
}

.mobile-menu-enter-active,
.mobile-menu-leave-active {
  transition: all 0.3s ease;
}

.mobile-menu-enter-from,
.mobile-menu-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}

@media (max-width: 768px) {
  .navbar__menu,
  .navbar__cta {
    display: none;
  }
  .navbar__toggle {
    display: flex;
  }
}
</style>
