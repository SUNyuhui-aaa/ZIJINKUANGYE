<script setup>
import { ref } from 'vue'

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  company: '',
  subject: '',
  message: ''
})

const contactInfo = ref([
  {
    icon: '📍',
    title: '公司地址',
    content: '福建省龙岩市上杭县紫金大道1号',
    detail: '紫金矿业集团总部'
  },
  {
    icon: '📞',
    title: '联系电话',
    content: '+86 597-3833108',
    detail: '工作日 9:00-18:00'
  },
  {
    icon: '📧',
    title: '电子邮箱',
    content: 'compliance@zijinmining.com',
    detail: '合规咨询专用邮箱'
  },
  {
    icon: '🌐',
    title: '官方网站',
    content: 'www.zijinmining.com',
    detail: '了解更多企业信息'
  }
])

const isSubmitting = ref(false)
const submitSuccess = ref(false)

const submitForm = async () => {
  isSubmitting.value = true
  
  // 模拟提交过程
  await new Promise(resolve => setTimeout(resolve, 1500))
  
  isSubmitting.value = false
  submitSuccess.value = true
  
  // 重置表单
  setTimeout(() => {
    contactForm.value = {
      name: '',
      email: '',
      phone: '',
      company: '',
      subject: '',
      message: ''
    }
    submitSuccess.value = false
  }, 3000)
}

const faqList = ref([
  {
    question: '如何获取特定国家的合规文档？',
    answer: '您可以在文档展示页面使用国家筛选功能，选择您感兴趣的国家，系统会自动展示相关合规文档。'
  },
  {
    question: '文档采集后多久可以发布？',
    answer: '提交的文档将在24小时内完成审核，审核通过后即可在平台展示。'
  },
  {
    question: '是否提供合规培训服务？',
    answer: '是的，我们提供线上和线下的合规培训服务，详情请联系我们的合规团队。'
  },
  {
    question: '如何订阅合规信息更新？',
    answer: '您可以在个人中心设置订阅偏好，我们会定期推送最新的合规信息到您的邮箱。'
  }
])
</script>

<template>
  <div class="contact">
    <!-- Hero Section -->
    <section class="hero">
      <div class="container">
        <h1>联系我们</h1>
        <p class="subtitle">我们期待您的来信，随时为您提供帮助</p>
      </div>
    </section>

    <!-- Contact Info Cards -->
    <section class="contact-info">
      <div class="container">
        <div class="info-grid">
          <div v-for="info in contactInfo" :key="info.title" class="info-card">
            <div class="info-icon">{{ info.icon }}</div>
            <h3>{{ info.title }}</h3>
            <p class="info-content">{{ info.content }}</p>
            <p class="info-detail">{{ info.detail }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Contact Form & Map -->
    <section class="contact-main">
      <div class="container">
        <div class="contact-content">
          <!-- Contact Form -->
          <div class="form-section">
            <h2>在线留言</h2>
            <p class="form-description">有任何问题或建议，请填写以下表单，我们会尽快与您联系。</p>
            
            <form @submit.prevent="submitForm" class="contact-form">
              <div class="form-row two-columns">
                <div class="form-group">
                  <label for="name">姓名 *</label>
                  <input 
                    type="text" 
                    id="name" 
                    v-model="contactForm.name"
                    placeholder="请输入您的姓名"
                    required
                  />
                </div>
                <div class="form-group">
                  <label for="email">邮箱 *</label>
                  <input 
                    type="email" 
                    id="email" 
                    v-model="contactForm.email"
                    placeholder="请输入您的邮箱"
                    required
                  />
                </div>
              </div>

              <div class="form-row two-columns">
                <div class="form-group">
                  <label for="phone">电话</label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="contactForm.phone"
                    placeholder="请输入您的联系电话"
                  />
                </div>
                <div class="form-group">
                  <label for="company">公司</label>
                  <input 
                    type="text" 
                    id="company" 
                    v-model="contactForm.company"
                    placeholder="请输入您的公司名称"
                  />
                </div>
              </div>

              <div class="form-row">
                <div class="form-group">
                  <label for="subject">主题 *</label>
                  <input 
                    type="text" 
                    id="subject" 
                    v-model="contactForm.subject"
                    placeholder="请输入留言主题"
                    required
                  />
                </div>
              </div>

              <div class="form-row">
                <div class="form-group">
                  <label for="message">留言内容 *</label>
                  <textarea 
                    id="message" 
                    v-model="contactForm.message"
                    placeholder="请输入您的留言内容"
                    rows="6"
                    required
                  ></textarea>
                </div>
              </div>

              <div class="form-actions">
                <button type="submit" class="btn btn-primary" :disabled="isSubmitting">
                  <span v-if="isSubmitting">提交中...</span>
                  <span v-else>提交留言</span>
                </button>
                <button type="reset" class="btn btn-secondary">重置</button>
              </div>

              <div v-if="submitSuccess" class="success-message">
                <span class="icon">✅</span>
                留言提交成功！我们会尽快与您联系。
              </div>
            </form>
          </div>

          <!-- Map Section -->
          <div class="map-section">
            <h2>公司位置</h2>
            <div class="map-placeholder">
              <div class="map-content">
                <span class="icon">🗺️</span>
                <p>地图加载区域</p>
                <p class="address">福建省龙岩市上杭县紫金大道1号</p>
              </div>
            </div>
            <div class="map-info">
              <h3>交通指引</h3>
              <ul>
                <li><strong>飞机：</strong>可抵达厦门高崎国际机场，转乘大巴约3小时</li>
                <li><strong>高铁：</strong>可抵达龙岩站，转乘出租车约1小时</li>
                <li><strong>自驾：</strong>导航至"紫金矿业集团股份有限公司"</li>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- FAQ Section -->
    <section class="faq">
      <div class="container">
        <h2 class="section-title">常见问题</h2>
        <div class="faq-grid">
          <div v-for="(faq, index) in faqList" :key="index" class="faq-item">
            <h3>
              <span class="q-icon">Q</span>
              {{ faq.question }}
            </h3>
            <p>
              <span class="a-icon">A</span>
              {{ faq.answer }}
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Business Hours -->
    <section class="business-hours">
      <div class="container">
        <h2>工作时间</h2>
        <div class="hours-grid">
          <div class="hours-card">
            <h3>客服热线</h3>
            <p class="time">周一至周五 9:00 - 18:00</p>
            <p class="note">法定节假日除外</p>
          </div>
          <div class="hours-card">
            <h3>在线咨询</h3>
            <p class="time">周一至周五 9:00 - 18:00</p>
            <p class="note">工作时间内即时响应</p>
          </div>
          <div class="hours-card">
            <h3>邮件回复</h3>
            <p class="time">24小时内回复</p>
            <p class="note">工作日优先处理</p>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped>
.contact {
  background: #f8fafc;
}

/* Hero Section */
.hero {
  position: relative;
  padding: 80px 20px;
  text-align: center;
  color: white;
  overflow: hidden;
  background: radial-gradient(ellipse at center, #1a237e 0%, #0d1117 50%, #0a0f1a 100%);
}

.hero::before {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  width: 150%;
  height: 150%;
  transform: translate(-50%, -50%);
  background: conic-gradient(
    from 0deg,
    transparent 0deg,
    rgba(255, 215, 0, 0.1) 10deg,
    transparent 20deg,
    transparent 30deg,
    rgba(255, 215, 0, 0.1) 40deg,
    transparent 50deg,
    transparent 60deg,
    rgba(255, 215, 0, 0.1) 70deg,
    transparent 80deg,
    transparent 90deg,
    rgba(255, 215, 0, 0.1) 100deg,
    transparent 110deg,
    transparent 120deg,
    rgba(255, 215, 0, 0.1) 130deg,
    transparent 140deg,
    transparent 150deg,
    rgba(255, 215, 0, 0.1) 160deg,
    transparent 170deg,
    transparent 180deg,
    rgba(255, 215, 0, 0.1) 190deg,
    transparent 200deg,
    transparent 210deg,
    rgba(255, 215, 0, 0.1) 220deg,
    transparent 230deg,
    transparent 240deg,
    rgba(255, 215, 0, 0.1) 250deg,
    transparent 260deg,
    transparent 270deg,
    rgba(255, 215, 0, 0.1) 280deg,
    transparent 290deg,
    transparent 300deg,
    rgba(255, 215, 0, 0.1) 310deg,
    transparent 320deg,
    transparent 330deg,
    rgba(255, 215, 0, 0.1) 340deg,
    transparent 350deg,
    transparent 360deg
  );
}

.hero::after {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: radial-gradient(ellipse at center, rgba(255, 215, 0, 0.05) 0%, transparent 50%);
}

.hero .container {
  position: relative;
  z-index: 2;
}

.hero h1 {
  font-size: 48px;
  margin-bottom: 16px;
}

.subtitle {
  font-size: 20px;
  opacity: 0.9;
}

.container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 20px;
}

/* Contact Info */
.contact-info {
  padding: 60px 0;
  background: white;
}

.info-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 30px;
}

.info-card {
  text-align: center;
  padding: 30px 20px;
  background: #f8fafc;
  border-radius: 12px;
  transition: all 0.3s ease;
}

.info-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
}

.info-icon {
  font-size: 40px;
  margin-bottom: 16px;
}

.info-card h3 {
  font-size: 18px;
  color: #1e3c72;
  margin-bottom: 12px;
}

.info-content {
  font-size: 16px;
  color: #333;
  margin-bottom: 8px;
  font-weight: 500;
}

.info-detail {
  font-size: 13px;
  color: #999;
}

/* Contact Main */
.contact-main {
  padding: 80px 0;
}

.contact-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
}

.form-section h2,
.map-section h2 {
  font-size: 28px;
  color: #1e3c72;
  margin-bottom: 16px;
}

.form-description {
  color: #666;
  margin-bottom: 30px;
}

.contact-form {
  background: white;
  padding: 40px;
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
}

.form-row {
  margin-bottom: 20px;
}

.form-row.two-columns {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.form-group label {
  font-weight: 500;
  color: #333;
  font-size: 14px;
}

.form-group input,
.form-group textarea {
  padding: 12px 16px;
  border: 1px solid #ddd;
  border-radius: 8px;
  font-size: 14px;
  transition: all 0.3s ease;
}

.form-group input:focus,
.form-group textarea:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.form-actions {
  display: flex;
  gap: 16px;
  margin-top: 10px;
}

.btn {
  padding: 12px 32px;
  border-radius: 8px;
  font-size: 16px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s ease;
  border: none;
}

.btn-primary {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.btn-primary:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 10px 20px rgba(102, 126, 234, 0.3);
}

.btn-primary:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.btn-secondary {
  background: #f5f7fa;
  color: #666;
  border: 1px solid #ddd;
}

.btn-secondary:hover {
  background: #e8ecf1;
}

.success-message {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 16px;
  background: #d4edda;
  color: #155724;
  border-radius: 8px;
  margin-top: 20px;
}

/* Map Section */
.map-section {
  display: flex;
  flex-direction: column;
}

.map-placeholder {
  background: linear-gradient(135deg, #e0e5ec 0%, #d0d5dc 100%);
  border-radius: 12px;
  height: 300px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 24px;
}

.map-content {
  text-align: center;
  color: #666;
}

.map-content .icon {
  font-size: 48px;
  display: block;
  margin-bottom: 12px;
}

.map-content .address {
  font-size: 14px;
  margin-top: 8px;
}

.map-info {
  background: white;
  padding: 24px;
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
}

.map-info h3 {
  font-size: 18px;
  color: #1e3c72;
  margin-bottom: 16px;
}

.map-info ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.map-info li {
  padding: 10px 0;
  border-bottom: 1px solid #f0f0f0;
  font-size: 14px;
  color: #666;
}

.map-info li:last-child {
  border-bottom: none;
}

.map-info li strong {
  color: #333;
}

/* FAQ Section */
.faq {
  padding: 80px 0;
  background: white;
}

.section-title {
  text-align: center;
  font-size: 36px;
  color: #1e3c72;
  margin-bottom: 50px;
}

.faq-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 30px;
}

.faq-item {
  background: #f8fafc;
  padding: 24px;
  border-radius: 12px;
}

.faq-item h3 {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  font-size: 16px;
  color: #1e3c72;
  margin-bottom: 12px;
}

.q-icon,
.a-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  font-size: 12px;
  font-weight: 700;
  flex-shrink: 0;
}

.q-icon {
  background: #667eea;
  color: white;
}

.a-icon {
  background: #764ba2;
  color: white;
}

.faq-item p {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  color: #666;
  font-size: 14px;
  line-height: 1.6;
  margin: 0;
}

/* Business Hours */
.business-hours {
  padding: 80px 0;
}

.business-hours h2 {
  text-align: center;
  font-size: 36px;
  color: #1e3c72;
  margin-bottom: 50px;
}

.hours-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 30px;
}

.hours-card {
  background: white;
  padding: 40px 30px;
  border-radius: 12px;
  text-align: center;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
}

.hours-card h3 {
  font-size: 20px;
  color: #1e3c72;
  margin-bottom: 16px;
}

.hours-card .time {
  font-size: 18px;
  color: #667eea;
  font-weight: 600;
  margin-bottom: 8px;
}

.hours-card .note {
  font-size: 13px;
  color: #999;
}

@media (max-width: 1024px) {
  .info-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .contact-content {
    grid-template-columns: 1fr;
  }
  
  .faq-grid {
    grid-template-columns: 1fr;
  }
  
  .hours-grid {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 768px) {
  .hero h1 {
    font-size: 32px;
  }
  
  .info-grid {
    grid-template-columns: 1fr;
  }
  
  .form-row.two-columns {
    grid-template-columns: 1fr;
  }
  
  .contact-form {
    padding: 24px;
  }
  
  .section-title {
    font-size: 28px;
  }
}
</style>
