<template>
  <section id="about" class="section about">
    <div class="section-container">
      <div class="about__inner">
        <div class="about__content">
          <div class="section-header" style="text-align: left;">
            <h2 class="section-title">
              关于<span class="highlight">我们</span>
            </h2>
          </div>

          <p class="about__text">
            成都康泰诺医药科技有限公司是一家专注于临床研究服务的医药科技企业，致力于为国内外制药企业、生物技术公司提供高质量、全方位的药物临床研发解决方案。
          </p>
          <p class="about__text">
            公司核心团队拥有丰富的临床研究经验，曾参与多项国家级重点药物研发项目。我们秉承"科学、严谨、高效、创新"的服务理念，严格遵循ICH-GCP和NMPA相关法规要求，确保每一项研究的数据质量和受试者安全。
          </p>
          <p class="about__text">
            经过多年的深耕发展，康泰诺已与全国多家三甲医院、科研机构和制药企业建立了长期稳定的合作关系，累计完成临床研究项目500余项，涵盖肿瘤、心血管、内分泌、神经、呼吸等多个治疗领域。
          </p>

          <div class="about__cta">
            <el-button type="primary" class="about__btn" @click="scrollTo('#contact')">
              了解更多
              <el-icon><ArrowRight /></el-icon>
            </el-button>
          </div>
        </div>

        <div class="about__stats">
          <div v-for="stat in stats" :key="stat.label" class="about__stat-card">
            <span class="about__stat-number">{{ stat.number }}</span>
            <span class="about__stat-label">{{ stat.label }}</span>
            <p class="about__stat-desc">{{ stat.desc }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const stats = [
  {
    number: '500+',
    label: '累计项目',
    desc: '完成的临床研究项目总数'
  },
  {
    number: '200+',
    label: '合作中心',
    desc: '覆盖全国的临床研究网络'
  },
  {
    number: '50+',
    label: '专业团队',
    desc: '经验丰富的临床研究专家'
  },
  {
    number: '15+',
    label: '行业深耕',
    desc: '持续深耕临床研究领域'
  }
]

function scrollTo(anchor) {
  const el = document.querySelector(anchor)
  if (el) {
    el.scrollIntoView({ behavior: 'smooth' })
  }
}
</script>

<style scoped>
.about {
  padding: 120px 0;
  position: relative;
}

.about__inner {
  display: flex;
  align-items: center;
  gap: 80px;
}

.about__content {
  flex: 1;
  min-width: 0;
}

.about__text {
  font-size: 15px;
  color: #8888a0;
  line-height: 1.9;
  margin-bottom: 20px;
}

.about__cta {
  margin-top: 32px;
}

.about__btn {
  background: linear-gradient(135deg, #00d4ff, #7b61ff) !important;
  border: none !important;
  padding: 12px 28px !important;
  font-size: 15px !important;
  font-weight: 600 !important;
  border-radius: 10px !important;
  transition: all 0.3s ease !important;
}

.about__btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 30px rgba(0, 212, 255, 0.3) !important;
}

.about__btn .el-icon {
  margin-left: 6px;
}

/* Stats side */
.about__stats {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 20px;
  flex-shrink: 0;
}

.about__stat-card {
  width: 200px;
  padding: 32px 24px;
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(255, 255, 255, 0.05);
  text-align: center;
  transition: all 0.4s ease;
}

.about__stat-card:hover {
  border-color: rgba(0, 212, 255, 0.2);
  transform: translateY(-4px);
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.2);
}

.about__stat-number {
  display: block;
  font-size: 36px;
  font-weight: 800;
  background: linear-gradient(135deg, #00d4ff, #7b61ff);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin-bottom: 8px;
}

.about__stat-label {
  display: block;
  font-size: 16px;
  font-weight: 600;
  color: #ffffff;
  margin-bottom: 8px;
}

.about__stat-desc {
  font-size: 13px;
  color: #666680;
  line-height: 1.5;
}

@media (max-width: 1024px) {
  .about__inner {
    flex-direction: column;
    gap: 48px;
  }
  .about__stats {
    width: 100%;
    grid-template-columns: repeat(4, 1fr);
  }
  .about__stat-card {
    width: auto;
  }
}

@media (max-width: 768px) {
  .about__stats {
    grid-template-columns: repeat(2, 1fr);
  }
}
</style>
