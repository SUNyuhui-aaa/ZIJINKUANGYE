<script setup>
const currentYear = new Date().getFullYear()

const footerLinks = {
  platform: [
    { label: '首页', id: 'home' },
    { label: '文本采集', id: 'collection' },
    { label: '文档展示', id: 'documents' },
    { label: '关于我们', id: 'about' },
    { label: '联系我们', id: 'contact' }
  ],
  resources: [
    { label: '合规指南', url: '#' },
    { label: '政策解读', url: '#' },
    { label: '培训资料', url: '#' },
    { label: '常见问题', url: '#' }
  ],
  legal: [
    { label: '隐私政策', url: '#' },
    { label: '使用条款', url: '#' },
    { label: '版权声明', url: '#' },
    { label: '免责声明', url: '#' }
  ]
}

const socialLinks = [
  { name: '微信', icon: '💬', url: '#' },
  { name: '微博', icon: '📢', url: '#' },
  { name: 'LinkedIn', icon: '💼', url: '#' }
]

const emit = defineEmits(['navigate'])

const handleNavigate = (page) => {
  emit('navigate', page)
  window.scrollTo({ top: 0, behavior: 'smooth' })
}
</script>

<template>
  <footer class="footer">
    <div class="footer-main">
      <div class="container">
        <div class="footer-grid">
          <!-- Company Info -->
          <div class="footer-section company-info">
            <div class="footer-logo">
              <span class="logo-icon">⛏️</span>
              <div class="logo-text">
                <h3>紫金矿业</h3>
                <p>跨境合规文本采集与前端展示平台</p>
              </div>
            </div>
            <p class="company-description">
              为全球矿业企业提供一站式跨境合规信息管理解决方案，助力企业合规经营，降低合规风险。
            </p>
            <div class="social-links">
              <a 
                v-for="social in socialLinks" 
                :key="social.name"
                :href="social.url"
                class="social-link"
                :title="social.name"
              >
                {{ social.icon }}
              </a>
            </div>
          </div>

          <!-- Platform Links -->
          <div class="footer-section">
            <h4>平台导航</h4>
            <ul class="footer-links">
              <li v-for="link in footerLinks.platform" :key="link.id">
                <a @click="handleNavigate(link.id)">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <!-- Resources Links -->
          <div class="footer-section">
            <h4>资源中心</h4>
            <ul class="footer-links">
              <li v-for="link in footerLinks.resources" :key="link.label">
                <a :href="link.url">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <!-- Legal Links -->
          <div class="footer-section">
            <h4>法律信息</h4>
            <ul class="footer-links">
              <li v-for="link in footerLinks.legal" :key="link.label">
                <a :href="link.url">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <!-- Contact Info -->
          <div class="footer-section contact-info">
            <h4>联系方式</h4>
            <div class="contact-item">
              <span class="icon">📍</span>
              <span>福建省龙岩市上杭县紫金大道1号</span>
            </div>
            <div class="contact-item">
              <span class="icon">📞</span>
              <span>+86 597-3833108</span>
            </div>
            <div class="contact-item">
              <span class="icon">📧</span>
              <span>compliance@zijinmining.com</span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Footer Bottom -->
    <div class="footer-bottom">
      <div class="container">
        <div class="bottom-content">
          <div class="copyright">
            <p>&copy; {{ currentYear }} 紫金矿业集团股份有限公司 版权所有</p>
            <p class="icp">闽ICP备XXXXXXXX号-1</p>
          </div>
          <div class="footer-stats">
            <span>文档总数：12,580+</span>
            <span>覆盖国家：68+</span>
            <span>用户满意度：98.5%</span>
          </div>
        </div>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
  color: white;
}

.footer-main {
  padding: 60px 0 40px;
}

.container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 20px;
}

.footer-grid {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr 1fr 1.5fr;
  gap: 40px;
}

.footer-section h4 {
  font-size: 18px;
  margin-bottom: 20px;
  font-weight: 600;
  color: white;
}

/* Company Info */
.company-info {
  padding-right: 40px;
}

.footer-logo {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 20px;
}

.logo-icon {
  font-size: 32px;
  background: rgba(255, 255, 255, 0.2);
  padding: 8px;
  border-radius: 8px;
}

.logo-text h3 {
  font-size: 20px;
  margin: 0;
  color: white;
}

.logo-text p {
  font-size: 12px;
  color: rgba(255, 255, 255, 0.8);
  margin: 4px 0 0;
}

.company-description {
  color: rgba(255, 255, 255, 0.8);
  font-size: 14px;
  line-height: 1.6;
  margin-bottom: 20px;
}

.social-links {
  display: flex;
  gap: 12px;
}

.social-link {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 8px;
  font-size: 20px;
  transition: all 0.3s ease;
  cursor: pointer;
}

.social-link:hover {
  background: rgba(255, 255, 255, 0.2);
  transform: translateY(-3px);
}

/* Footer Links */
.footer-links {
  list-style: none;
  padding: 0;
  margin: 0;
}

.footer-links li {
  margin-bottom: 12px;
}

.footer-links a {
  color: rgba(255, 255, 255, 0.8);
  text-decoration: none;
  font-size: 14px;
  transition: all 0.3s ease;
  cursor: pointer;
}

.footer-links a:hover {
  color: white;
  padding-left: 5px;
}

/* Contact Info */
.contact-item {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 12px;
  font-size: 14px;
  color: rgba(255, 255, 255, 0.8);
}

.contact-item .icon {
  font-size: 16px;
}

/* Footer Bottom */
.footer-bottom {
  background: rgba(0, 0, 0, 0.2);
  padding: 20px 0;
}

.bottom-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.copyright p {
  margin: 0;
  font-size: 13px;
  color: rgba(255, 255, 255, 0.7);
}

.copyright .icp {
  margin-top: 4px;
  font-size: 12px;
}

.footer-stats {
  display: flex;
  gap: 30px;
  font-size: 13px;
  color: rgba(255, 255, 255, 0.7);
}

.footer-stats span {
  display: flex;
  align-items: center;
}

@media (max-width: 1024px) {
  .footer-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 30px;
  }
  
  .company-info {
    grid-column: span 2;
    padding-right: 0;
  }
  
  .contact-info {
    grid-column: span 2;
  }
}

@media (max-width: 768px) {
  .footer-grid {
    grid-template-columns: 1fr;
    gap: 30px;
  }
  
  .company-info,
  .contact-info {
    grid-column: span 1;
  }
  
  .bottom-content {
    flex-direction: column;
    gap: 16px;
    text-align: center;
  }
  
  .footer-stats {
    flex-direction: column;
    gap: 8px;
  }
}
</style>
