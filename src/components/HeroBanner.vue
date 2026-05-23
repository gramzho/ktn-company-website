<template>
  <section id="hero" class="hero">
    <!-- Background glow effects -->
    <div class="hero__glow hero__glow--1"></div>
    <div class="hero__glow hero__glow--2"></div>

    <!-- Grid overlay -->
    <div class="hero__grid"></div>

    <div class="hero__content">
      <div class="hero__badge">
        <span class="hero__badge-dot"></span>
        领先的医药科技服务商
      </div>

      <h1 class="hero__title">
        成都康泰诺
        <span class="gradient-text">医药科技</span>
      </h1>

      <p class="hero__subtitle">
        专注于为制药企业提供全方位、高质量的临床研究服务，
        <br class="hide-mobile" />
        助力创新药物研发，守护人类健康未来
      </p>

      <div class="hero__actions">
        <el-button type="primary" class="hero__btn hero__btn--primary" @click="scrollTo('#services')">
          了解详情
          <el-icon class="hero__btn-icon"><ArrowRight /></el-icon>
        </el-button>
        <el-button class="hero__btn hero__btn--outline" @click="scrollTo('#contact')">
          联系我们
        </el-button>
      </div>

      <div class="hero__stats">
        <div v-for="stat in stats" :key="stat.label" class="hero__stat-item">
          <span class="hero__stat-number">{{ stat.number }}</span>
          <span class="hero__stat-label">{{ stat.label }}</span>
        </div>
      </div>
    </div>

    <!-- Scroll indicator -->
    <div class="hero__scroll">
      <span class="hero__scroll-text">向下滚动</span>
      <div class="hero__scroll-line"></div>
    </div>
  </section>
</template>

<script setup>
const stats = [
  { number: '500+', label: '合作项目' },
  { number: '50+', label: '合作伙伴' },
  { number: '98%', label: '客户满意' },
  { number: '15+', label: '行业经验' }
]

function scrollTo(anchor) {
  const el = document.querySelector(anchor)
  if (el) {
    el.scrollIntoView({ behavior: 'smooth' })
  }
}
</script>

<style scoped>
.hero {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  padding: 120px 24px 80px;
}

/* Glow effects */
.hero__glow {
  position: absolute;
  border-radius: 50%;
  filter: blur(120px);
  pointer-events: none;
}

.hero__glow--1 {
  width: 600px;
  height: 600px;
  background: rgba(0, 212, 255, 0.08);
  top: -200px;
  right: -200px;
}

.hero__glow--2 {
  width: 500px;
  height: 500px;
  background: rgba(123, 97, 255, 0.06);
  bottom: -150px;
  left: -150px;
}

/* Grid overlay */
.hero__grid {
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(rgba(255, 255, 255, 0.02) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 255, 255, 0.02) 1px, transparent 1px);
  background-size: 60px 60px;
  mask-image: radial-gradient(ellipse 80% 60% at center, black 30%, transparent 70%);
  -webkit-mask-image: radial-gradient(ellipse 80% 60% at center, black 30%, transparent 70%);
}

.hero__content {
  position: relative;
  z-index: 2;
  text-align: center;
  max-width: 900px;
  animation: fadeInUp 1s ease-out;
}

.hero__badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 8px 20px;
  border-radius: 100px;
  background: rgba(0, 212, 255, 0.08);
  border: 1px solid rgba(0, 212, 255, 0.15);
  font-size: 14px;
  color: #00d4ff;
  margin-bottom: 32px;
}

.hero__badge-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #00d4ff;
  animation: pulse-dot 2s ease-in-out infinite;
}

@keyframes pulse-dot {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.3; }
}

.hero__title {
  font-size: 56px;
  font-weight: 800;
  color: #ffffff;
  line-height: 1.15;
  margin-bottom: 24px;
  letter-spacing: -1px;
}

.hero__subtitle {
  font-size: 18px;
  color: #8888a0;
  line-height: 1.8;
  margin-bottom: 40px;
}

.hero__actions {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 16px;
  margin-bottom: 64px;
}

.hero__btn {
  height: 52px !important;
  padding: 0 32px !important;
  font-size: 16px !important;
  font-weight: 600 !important;
  border-radius: 12px !important;
  transition: all 0.3s ease !important;
}

.hero__btn--primary {
  background: linear-gradient(135deg, #00d4ff, #7b61ff) !important;
  border: none !important;
}

.hero__btn--primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 30px rgba(0, 212, 255, 0.3) !important;
}

.hero__btn-icon {
  margin-left: 6px;
}

.hero__btn--outline {
  background: transparent !important;
  border: 1px solid rgba(255, 255, 255, 0.15) !important;
  color: #ffffff !important;
}

.hero__btn--outline:hover {
  border-color: #00d4ff !important;
  color: #00d4ff !important;
  transform: translateY(-2px);
}

/* Stats */
.hero__stats {
  display: flex;
  justify-content: center;
  gap: 48px;
  padding-top: 40px;
  border-top: 1px solid rgba(255, 255, 255, 0.06);
}

.hero__stat-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
}

.hero__stat-number {
  font-size: 32px;
  font-weight: 800;
  background: linear-gradient(135deg, #00d4ff, #7b61ff);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.hero__stat-label {
  font-size: 14px;
  color: #666680;
}

/* Scroll indicator */
.hero__scroll {
  position: absolute;
  bottom: 32px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  animation: fadeIn 2s ease-out 1s both;
}

.hero__scroll-text {
  font-size: 12px;
  color: #444458;
  letter-spacing: 2px;
  text-transform: uppercase;
}

.hero__scroll-line {
  width: 1px;
  height: 32px;
  background: linear-gradient(to bottom, #00d4ff, transparent);
  animation: scroll-line 2s ease-in-out infinite;
}

@keyframes scroll-line {
  0% { transform: scaleY(0.3); opacity: 0.3; }
  50% { transform: scaleY(1); opacity: 1; }
  100% { transform: scaleY(0.3); opacity: 0.3; }
}

@keyframes fadeInUp {
  from { opacity: 0; transform: translateY(40px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

@media (max-width: 768px) {
  .hero__title {
    font-size: 32px;
  }
  .hero__subtitle {
    font-size: 15px;
  }
  .hero__stats {
    gap: 24px;
    flex-wrap: wrap;
  }
  .hero__stat-number {
    font-size: 24px;
  }
  .hero__actions {
    flex-direction: column;
  }
  .hero__btn {
    width: 100%;
  }
  .hide-mobile {
    display: none;
  }
}
</style>
