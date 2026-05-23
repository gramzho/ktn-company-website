<template>
  <section id="contact" class="section contact">
    <div class="section-container">
      <div class="section-header">
        <h2 class="section-title">
          联系<span class="highlight">我们</span>
        </h2>
        <p class="section-subtitle">
          如有合作意向或任何疑问，欢迎与我们取得联系
        </p>
      </div>

      <div class="contact__inner">
        <div class="contact__info">
          <div class="contact__info-header">
            <h3 class="contact__info-title">联系方式</h3>
            <p class="contact__info-desc">期待与您的合作</p>
          </div>

          <div v-for="item in contactInfo" :key="item.label" class="contact__info-item">
            <div class="contact__info-icon">
              <el-icon :size="20"><component :is="item.icon" /></el-icon>
            </div>
            <div>
              <span class="contact__info-label">{{ item.label }}</span>
              <span class="contact__info-value">{{ item.value }}</span>
            </div>
          </div>
        </div>

        <div class="contact__form">
          <el-form
            ref="formRef"
            :model="formData"
            :rules="rules"
            label-position="top"
            size="large"
          >
            <el-row :gutter="20">
              <el-col :span="12">
                <el-form-item label="姓名" prop="name">
                  <el-input
                    v-model="formData.name"
                    placeholder="请输入您的姓名"
                    class="contact__input"
                  />
                </el-form-item>
              </el-col>
              <el-col :span="12">
                <el-form-item label="电话" prop="phone">
                  <el-input
                    v-model="formData.phone"
                    placeholder="请输入您的电话"
                    class="contact__input"
                  />
                </el-form-item>
              </el-col>
            </el-row>
            <el-form-item label="邮箱" prop="email">
              <el-input
                v-model="formData.email"
                placeholder="请输入您的邮箱"
                class="contact__input"
              />
            </el-form-item>
            <el-form-item label="留言" prop="message">
              <el-input
                v-model="formData.message"
                type="textarea"
                :rows="4"
                placeholder="请输入您的留言内容..."
                class="contact__input"
              />
            </el-form-item>
            <el-form-item>
              <el-button type="primary" class="contact__submit" @click="onSubmit">
                提交留言
                <el-icon><Promotion /></el-icon>
              </el-button>
            </el-form-item>
          </el-form>
        </div>
      </div>
    </div>

    <!-- Footer -->
    <footer class="footer">
      <div class="section-container">
        <div class="footer__main">
          <div class="footer__brand">
            <img src="/logo.png" alt="康泰诺" class="footer__logo" />
            <p class="footer__desc">
              成都康泰诺医药科技有限公司<br />
              专注临床研究，助力医药创新
            </p>
          </div>
          <div class="footer__links">
            <div class="footer__link-group">
              <h4 class="footer__link-title">快速链接</h4>
              <a v-for="item in quickLinks" :key="item.label" :href="item.anchor" class="footer__link">{{ item.label }}</a>
            </div>
            <div class="footer__link-group">
              <h4 class="footer__link-title">服务领域</h4>
              <span v-for="item in serviceAreas" :key="item" class="footer__link">{{ item }}</span>
            </div>
          </div>
        </div>
        <div class="footer__bottom">
          <span>&copy; {{ year }} 成都康泰诺医药科技有限公司 All Rights Reserved.</span>
          <span>蜀ICP备XXXXXXXX号</span>
        </div>
      </div>
    </footer>
  </section>
</template>

<script setup>
import { reactive, ref } from 'vue'
import { ElMessage } from 'element-plus'

const year = new Date().getFullYear()

const formRef = ref(null)
const formData = reactive({
  name: '',
  phone: '',
  email: '',
  message: ''
})

const rules = {
  name: [{ required: true, message: '请输入姓名', trigger: 'blur' }],
  email: [
    { required: true, message: '请输入邮箱', trigger: 'blur' },
    { type: 'email', message: '请输入有效的邮箱地址', trigger: 'blur' }
  ],
  message: [{ required: true, message: '请输入留言内容', trigger: 'blur' }]
}

const contactInfo = [
  { icon: 'Location', label: '地址', value: '中国（四川）自由贸易试验区成都高新区天府大道中段688号' },
  { icon: 'Phone', label: '电话', value: '028-XXXXXXXX' },
  { icon: 'Message', label: '邮箱', value: 'contact@ktnsmo.com' },
  { icon: 'Clock', label: '工作时间', value: '周一至周五 9:00 - 18:00' }
]

const quickLinks = [
  { label: '首页', anchor: '#hero' },
  { label: '核心服务', anchor: '#services' },
  { label: '解决方案', anchor: '#products' },
  { label: '关于我们', anchor: '#about' }
]

const serviceAreas = [
  '临床研究设计',
  '数据管理与统计',
  '注册申报服务',
  '临床监查',
  '医学撰写',
  'SMO服务'
]

function onSubmit() {
  formRef.value?.validate((valid) => {
    if (valid) {
      ElMessage.success('留言已提交，我们会尽快与您联系！')
      formData.name = ''
      formData.phone = ''
      formData.email = ''
      formData.message = ''
    }
  })
}
</script>

<style scoped>
.contact {
  padding: 120px 0 0;
  position: relative;
}

.contact__inner {
  display: flex;
  gap: 64px;
}

/* Info side */
.contact__info {
  flex: 1;
  min-width: 0;
}

.contact__info-header {
  margin-bottom: 36px;
}

.contact__info-title {
  font-size: 24px;
  font-weight: 700;
  color: #ffffff;
  margin-bottom: 8px;
}

.contact__info-desc {
  font-size: 15px;
  color: #8888a0;
}

.contact__info-item {
  display: flex;
  align-items: flex-start;
  gap: 16px;
  margin-bottom: 28px;
}

.contact__info-icon {
  width: 44px;
  height: 44px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, rgba(0, 212, 255, 0.1), rgba(123, 97, 255, 0.1));
  color: #00d4ff;
  flex-shrink: 0;
}

.contact__info-label {
  display: block;
  font-size: 13px;
  color: #666680;
  margin-bottom: 2px;
}

.contact__info-value {
  display: block;
  font-size: 15px;
  color: #d0d0e0;
  line-height: 1.5;
}

/* Form side */
.contact__form {
  flex: 1;
  min-width: 0;
  padding: 40px;
  border-radius: 20px;
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(255, 255, 255, 0.05);
}

.contact__input {
  --el-input-bg-color: rgba(255, 255, 255, 0.04) !important;
  --el-input-border-color: rgba(255, 255, 255, 0.08) !important;
  --el-input-text-color: #e0e0e0 !important;
  --el-input-hover-border-color: rgba(0, 212, 255, 0.3) !important;
  --el-input-focus-border-color: #00d4ff !important;
  --el-input-placeholder-color: #555568 !important;
}

.contact__input :deep(.el-input__wrapper),
.contact__input :deep(.el-textarea__wrapper) {
  background-color: rgba(255, 255, 255, 0.04) !important;
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 10px;
  box-shadow: none !important;
}

.contact__input :deep(.el-input__wrapper:hover),
.contact__input :deep(.el-textarea__wrapper:hover) {
  border-color: rgba(0, 212, 255, 0.3);
}

.contact__submit {
  background: linear-gradient(135deg, #00d4ff, #7b61ff) !important;
  border: none !important;
  padding: 12px 32px !important;
  font-size: 15px !important;
  font-weight: 600 !important;
  border-radius: 10px !important;
  transition: all 0.3s ease !important;
}

.contact__submit:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 30px rgba(0, 212, 255, 0.3) !important;
}

.contact__submit .el-icon {
  margin-left: 6px;
}

/* ===== Footer ===== */
.footer {
  margin-top: 80px;
  padding: 64px 0 32px;
  border-top: 1px solid rgba(255, 255, 255, 0.05);
}

.footer__main {
  display: flex;
  justify-content: space-between;
  gap: 64px;
  margin-bottom: 48px;
}

.footer__brand {
  max-width: 300px;
}

.footer__logo {
  height: 40px;
  width: auto;
  margin-bottom: 16px;
}

.footer__desc {
  font-size: 14px;
  color: #666680;
  line-height: 1.7;
}

.footer__links {
  display: flex;
  gap: 64px;
}

.footer__link-group {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.footer__link-title {
  font-size: 14px;
  font-weight: 600;
  color: #ffffff;
  margin-bottom: 4px;
}

.footer__link {
  font-size: 14px;
  color: #666680;
  cursor: pointer;
  transition: color 0.3s ease;
}

.footer__link:hover {
  color: #00d4ff;
}

.footer__bottom {
  padding-top: 24px;
  border-top: 1px solid rgba(255, 255, 255, 0.05);
  display: flex;
  justify-content: space-between;
  font-size: 13px;
  color: #444458;
}

@media (max-width: 900px) {
  .contact__inner {
    flex-direction: column;
  }
  .footer__main {
    flex-direction: column;
    gap: 32px;
  }
  .footer__links {
    gap: 32px;
  }
  .footer__bottom {
    flex-direction: column;
    gap: 8px;
    text-align: center;
  }
}

@media (max-width: 640px) {
  .contact__form {
    padding: 24px;
  }
}
</style>
