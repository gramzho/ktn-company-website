<template>
  <section id="services" class="section features">
    <div class="section-container">
      <div class="section-header">
        <h2 class="section-title">
          核心<span class="highlight">服务</span>
        </h2>
        <p class="section-subtitle">
          我们提供覆盖药物研发全周期的临床研究服务，以专业能力和严格标准，为客户创造卓越价值
        </p>
      </div>

      <div class="features__grid">
        <div
          v-for="(item, index) in features"
          :key="item.title"
          class="features__card"
          :style="{ animationDelay: `${index * 0.1}s` }"
        >
          <div class="features__icon">
            <el-icon :size="28"><component :is="item.icon" /></el-icon>
          </div>
          <h3 class="features__title">{{ item.title }}</h3>
          <p class="features__desc">{{ item.desc }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const features = [
  {
    icon: 'Microscope',
    title: '临床研究设计',
    desc: '提供科学严谨的临床试验方案设计，包括I-IV期临床研究、生物等效性试验等，确保研究方案的创新性与可执行性。'
  },
  {
    icon: 'DataBoard',
    title: '数据管理与统计',
    desc: '采用国际标准的数据管理系统，提供EDC解决方案、数据清洗、统计分析等全方位数据服务，确保数据质量的可靠完整。'
  },
  {
    icon: 'Document',
    title: '注册申报服务',
    desc: '熟悉NMPA、CDE审批流程，提供药品注册申报、补充申请、变更管理等一站式服务，加速产品上市进程。'
  },
  {
    icon: 'UserFilled',
    title: '临床监查',
    desc: '专业的临床监查团队，严格遵循GCP规范，对临床试验全过程进行质量监控，保障受试者权益和试验数据真实完整。'
  },
  {
    icon: 'Files',
    title: '医学撰写',
    desc: '提供临床研究方案、研究者手册、临床研究报告、学术论文等各类医学文档的专业撰写服务。'
  },
  {
    icon: 'Connection',
    title: 'SMO服务',
    desc: '提供专业的现场管理服务，包括研究中心筛选、机构沟通、受试者招募与管理、现场协调等全方位支持。'
  }
]
</script>

<style scoped>
.features {
  padding: 120px 0;
  position: relative;
}

.features__grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.features__card {
  padding: 36px 28px;
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(255, 255, 255, 0.05);
  transition: all 0.4s ease;
  animation: fadeInUp 0.6s ease-out both;
}

.features__card:hover {
  background: rgba(255, 255, 255, 0.04);
  border-color: rgba(0, 212, 255, 0.2);
  transform: translateY(-4px);
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.3);
}

.features__icon {
  width: 56px;
  height: 56px;
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, rgba(0, 212, 255, 0.12), rgba(123, 97, 255, 0.12));
  color: #00d4ff;
  margin-bottom: 20px;
}

.features__title {
  font-size: 20px;
  font-weight: 700;
  color: #ffffff;
  margin-bottom: 12px;
}

.features__desc {
  font-size: 14px;
  color: #8888a0;
  line-height: 1.7;
}

@keyframes fadeInUp {
  from { opacity: 0; transform: translateY(30px); }
  to { opacity: 1; transform: translateY(0); }
}

@media (max-width: 1024px) {
  .features__grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 640px) {
  .features {
    padding: 80px 0;
  }
  .features__grid {
    grid-template-columns: 1fr;
  }
}
</style>
