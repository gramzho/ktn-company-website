<template>
  <section id="products" class="section products">
    <div class="section-container">
      <div class="section-header">
        <h2 class="section-title">
          解决<span class="highlight">方案</span>
        </h2>
        <p class="section-subtitle">
          针对不同阶段和类型的药品研发需求，我们提供定制化的临床研究解决方案
        </p>
      </div>

      <div class="products__list">
        <div
          v-for="(item, index) in products"
          :key="item.title"
          class="products__card"
          :class="{ 'products__card--reverse': index % 2 === 1 }"
        >
          <div class="products__visual">
            <div class="products__visual-bg"></div>
            <el-icon :size="48" class="products__visual-icon"><component :is="item.icon" /></el-icon>
          </div>
          <div class="products__info">
            <span class="products__tag">{{ item.tag }}</span>
            <h3 class="products__title">{{ item.title }}</h3>
            <p class="products__desc">{{ item.desc }}</p>
            <ul class="products__points">
              <li v-for="point in item.points" :key="point" class="products__point">
                <el-icon :size="16"><Check /></el-icon>
                <span>{{ point }}</span>
              </li>
            </ul>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const products = [
  {
    icon: 'TrophyBase',
    tag: '创新药',
    title: '创新药物临床研发解决方案',
    desc: '为创新药物提供从IND到NDA的全流程临床研究服务，涵盖肿瘤、自身免疫、代谢疾病等多个治疗领域。',
    points: [
      'I-IV期临床试验设计与执行',
      '国际多中心临床研究(MRCT)',
      '孤儿药临床试验策略咨询',
      '创新药上市后研究(PMS)'
    ]
  },
  {
    icon: 'Pills',
    tag: '仿制药',
    title: '仿制药一致性评价解决方案',
    desc: '严格遵循国家一致性评价标准，提供BE试验和临床有效性研究的全流程服务，助力仿制药快速通过评审。',
    points: [
      '生物等效性(BE)试验',
      '预BE及正式BE研究',
      '高变异药物BE方案优化',
      'BE试验豁免策略评估'
    ]
  },
  {
    icon: 'Medal',
    tag: '医疗器械',
    title: '医疗器械临床评价解决方案',
    desc: '为各类医疗器械提供定制化的临床评价服务，包括临床试验、临床数据分析和注册申报支持。',
    points: [
      '医疗器械临床试验(CIP)',
      '临床评价报告(CER)撰写',
      '上市后临床随访研究(PMCF)',
      '同品种比对临床评价路径'
    ]
  }
]
</script>

<style scoped>
.products {
  padding: 120px 0;
  position: relative;
  background: rgba(255, 255, 255, 0.01);
}

.products__list {
  display: flex;
  flex-direction: column;
  gap: 32px;
}

.products__card {
  display: flex;
  align-items: center;
  gap: 64px;
  padding: 40px;
  border-radius: 20px;
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(255, 255, 255, 0.05);
  transition: all 0.4s ease;
}

.products__card:hover {
  background: rgba(255, 255, 255, 0.04);
  border-color: rgba(0, 212, 255, 0.15);
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.2);
}

.products__card--reverse {
  flex-direction: row-reverse;
}

/* Visual side */
.products__visual {
  flex-shrink: 0;
  width: 200px;
  height: 200px;
  border-radius: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  overflow: hidden;
}

.products__visual-bg {
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, rgba(0, 212, 255, 0.1), rgba(123, 97, 255, 0.1));
  border-radius: 20px;
}

.products__visual-icon {
  position: relative;
  z-index: 1;
  color: #00d4ff;
}

/* Info side */
.products__info {
  flex: 1;
  min-width: 0;
}

.products__tag {
  display: inline-block;
  padding: 4px 14px;
  border-radius: 100px;
  font-size: 12px;
  font-weight: 600;
  color: #00d4ff;
  background: rgba(0, 212, 255, 0.08);
  border: 1px solid rgba(0, 212, 255, 0.15);
  margin-bottom: 16px;
}

.products__title {
  font-size: 24px;
  font-weight: 700;
  color: #ffffff;
  margin-bottom: 12px;
}

.products__desc {
  font-size: 15px;
  color: #8888a0;
  line-height: 1.7;
  margin-bottom: 20px;
}

.products__points {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 10px;
}

.products__point {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
  color: #c0c0d0;
}

.products__point .el-icon {
  color: #00d4ff;
  flex-shrink: 0;
}

@media (max-width: 900px) {
  .products__card,
  .products__card--reverse {
    flex-direction: column;
    gap: 32px;
    padding: 28px;
  }
  .products__visual {
    width: 120px;
    height: 120px;
  }
  .products__points {
    grid-template-columns: 1fr;
  }
}
</style>
