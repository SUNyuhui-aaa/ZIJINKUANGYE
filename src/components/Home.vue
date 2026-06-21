<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const emit = defineEmits(['navigate'])

const keyStats = ref([
  { value: '5177.3', label: '矿产资源储量', unit: '万吨' },
  { value: '5220', label: '年营收额', unit: '亿元' },
  { value: '259.24', label: '安全环保指标', unit: '台' }
])

const carouselItems = ref([
  {
    id: 1,
    title: '紫金矿业集团',
    subtitle: '开发矿业 造福社会',
    description: '全球领先的综合性矿业集团，专注于金、铜、锂等核心金属的勘探与开发',
    gradient: 'linear-gradient(135deg, #0a1628 0%, #1e3c72 50%, #2a5298 100%)',
    icon: '⛏️'
  },
  {
    id: 2,
    title: '全球资源布局',
    subtitle: '业务覆盖17个国家',
    description: '海外资源储量、产量、利润及员工规模均已全面超过国内',
    gradient: 'linear-gradient(135deg, #1a237e 0%, #283593 50%, #3949ab 100%)',
    icon: '🌍'
  },
  {
    id: 3,
    title: '绿色可持续发展',
    subtitle: '2029年碳达峰 · 2050年碳中和',
    description: '践行绿水青山就是金山银山理念，打造绿色高技术矿业集团',
    gradient: 'linear-gradient(135deg, #0d47a1 0%, #1565c0 50%, #1976d2 100%)',
    icon: '🌱'
  }
])

const currentSlide = ref(0)
let carouselInterval = null

const startCarousel = () => {
  carouselInterval = setInterval(() => {
    currentSlide.value = (currentSlide.value + 1) % carouselItems.value.length
  }, 5000)
}

const stopCarousel = () => {
  if (carouselInterval) {
    clearInterval(carouselInterval)
  }
}

const goToSlide = (index) => {
  currentSlide.value = index
}

onMounted(() => {
  startCarousel()
})

onUnmounted(() => {
  stopCarousel()
})

const projects = ref([
  {
    id: 1,
    title: '紫金山金铜矿',
    subtitle: '国内最大金矿',
    description: '全球知名的大型露天矿山，采用先进的堆浸工艺',
    date: '2024-12-15',
    image: '⛏️'
  },
  {
    id: 2,
    title: '技术创新中心',
    subtitle: '国家级研发平台',
    description: '专注于低品位矿石利用和绿色开采技术研究',
    date: '2024-11-20',
    image: '🔬',
    featured: true
  },
  {
    id: 3,
    title: '塞尔维亚铜矿项目',
    subtitle: '海外旗舰项目',
    description: '欧洲最大铜矿之一，带动当地经济发展',
    date: '2024-10-08',
    image: '🌍'
  }
])

const milestones = ref([
  { year: '2000年', title: '公司成立', description: '在福建上杭成立，开启创业之路', icon: '🏛️' },
  { year: '2010年', title: '上市', description: '成功登陆上海证券交易所', icon: '📈' },
  { year: '2020年', title: '产能突破', description: '矿产铜产量突破50万吨', icon: '🎯' },
  { year: '2024年', title: '全球布局', description: '海外业务全面超越国内', icon: '🌐' }
])

const newsUpdates = ref([
  { title: '紫金矿业荣获中国ESG百强企业', category: '企业荣誉', date: '2024-12-20' },
  { title: '刚果金卡莫阿铜矿投产', category: '项目动态', date: '2024-12-18' },
  { title: '2024年度社会责任报告发布', category: '社会责任', date: '2024-12-15' }
])

const chartData = ref({
  labels: ['Q1', 'Q2', 'Q3', 'Q4'],
  values: [1200, 1400, 1300, 1520],
  growth: '+15%'
})

const handleNavigate = (page) => {
  emit('navigate', page)
}
</script>

<template>
  <div class="home">
    <!-- Hero Section with Carousel -->
    <section 
      class="hero" 
      @mouseenter="stopCarousel" 
      @mouseleave="startCarousel"
    >
      <div class="carousel">
          <div 
            v-for="(item, index) in carouselItems" 
            :key="item.id"
            class="carousel-slide"
            :class="{ active: index === currentSlide }"
            :style="{ background: item.gradient }"
          >
            <div class="slide-overlay"></div>
            <div class="slide-content">
              <span class="slide-icon">{{ item.icon }}</span>
              <h1>{{ item.title }}</h1>
              <p class="hero-subtitle">{{ item.subtitle }}</p>
              <p class="hero-desc">{{ item.description }}</p>
            </div>
          </div>
        
        <!-- Carousel Indicators -->
        <div class="carousel-indicators">
          <button 
            v-for="(item, index) in carouselItems" 
            :key="item.id"
            class="indicator"
            :class="{ active: index === currentSlide }"
            @click="goToSlide(index)"
          ></button>
        </div>
        
        <!-- Carousel Arrows -->
        <button class="carousel-arrow prev" @click="goToSlide((currentSlide - 1 + carouselItems.length) % carouselItems.length)">
          <span>‹</span>
        </button>
        <button class="carousel-arrow next" @click="goToSlide((currentSlide + 1) % carouselItems.length)">
          <span>›</span>
        </button>
      </div>
      
      <div class="hero-stats">
        <div v-for="stat in keyStats" :key="stat.label" class="hero-stat">
          <span class="stat-value">{{ stat.value }}</span>
          <span class="stat-label">{{ stat.label }}</span>
          <span class="stat-unit">{{ stat.unit }}</span>
        </div>
      </div>
    </section>

    <!-- Key Projects Section -->
    <section class="projects">
      <div class="container">
        <div class="section-header">
          <h2 class="section-title">重点项目</h2>
          <a href="#" class="view-more">查看更多 →</a>
        </div>
        <div class="projects-grid">
          <div 
            v-for="project in projects" 
            :key="project.id" 
            class="project-card"
            :class="{ 'featured': project.featured }"
          >
            <div class="project-image">
              <span class="image-icon">{{ project.image }}</span>
            </div>
            <div class="project-content">
              <h3 class="project-title">{{ project.title }}</h3>
              <p class="project-subtitle">{{ project.subtitle }}</p>
              <p class="project-desc">{{ project.description }}</p>
              <span class="project-date">{{ project.date }}</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Dual Section: Timeline + Analytics -->
    <section class="dual-section">
      <div class="container">
        <!-- Left: Milestones Timeline -->
        <div class="timeline-section">
          <div class="section-header">
            <h2 class="section-title">社会责任</h2>
            <p class="section-subtitle">担责任 · 赢信任</p>
          </div>
          <div class="timeline">
            <div 
              v-for="(milestone, index) in milestones" 
              :key="milestone.year"
              class="timeline-item"
            >
              <div class="timeline-line">
                <div class="timeline-dot"></div>
                <div v-if="index < milestones.length - 1" class="timeline-connector"></div>
              </div>
              <div class="timeline-content">
                <span class="milestone-icon">{{ milestone.icon }}</span>
                <span class="milestone-year">{{ milestone.year }}</span>
                <h4 class="milestone-title">{{ milestone.title }}</h4>
                <p class="milestone-desc">{{ milestone.description }}</p>
              </div>
            </div>
          </div>
        </div>

        <!-- Right: Analytics Panel -->
        <div class="analytics-section">
          <div class="analytics-header">
            <h3>实时数据看板</h3>
            <span class="update-badge">实时更新</span>
          </div>
          
          <!-- Small Stats Cards -->
          <div class="mini-stats">
            <div class="mini-stat-card">
              <span class="mini-stat-value">86.5%</span>
              <span class="mini-stat-label">设备利用率</span>
            </div>
            <div class="mini-stat-card">
              <span class="mini-stat-value">99.2%</span>
              <span class="mini-stat-label">安全达标率</span>
            </div>
            <div class="mini-stat-card">
              <span class="mini-stat-value">15%</span>
              <span class="mini-stat-label">能耗下降</span>
            </div>
          </div>

          <!-- Chart Card -->
          <div class="chart-card">
            <div class="chart-header">
              <span class="chart-title">季度营收趋势</span>
              <span class="chart-growth">{{ chartData.growth }}</span>
            </div>
            <div class="chart-content">
              <div class="bar-chart">
                <div 
                  v-for="(value, index) in chartData.values" 
                  :key="chartData.labels[index]"
                  class="bar-wrapper"
                >
                  <div 
                    class="bar" 
                    :style="{ height: (value / 1600 * 100) + '%' }"
                  ></div>
                  <span class="bar-label">{{ chartData.labels[index] }}</span>
                </div>
              </div>
            </div>
          </div>

          <!-- News Updates -->
          <div class="news-card">
            <div class="news-header">
              <h4>最新资讯</h4>
            </div>
            <div class="news-list">
              <div v-for="news in newsUpdates" :key="news.title" class="news-item">
                <span class="news-category">{{ news.category }}</span>
                <span class="news-title">{{ news.title }}</span>
                <span class="news-date">{{ news.date }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Features Section -->
    <section class="features">
      <div class="container">
        <div class="section-header">
          <h2 class="section-title">核心优势</h2>
        </div>
        <div class="features-grid">
          <div class="feature-card">
            <span class="feature-icon">💎</span>
            <h3>资源储备</h3>
            <p>铜资源量近1.1亿吨，黄金4610吨，锂资源跻身全球前十</p>
          </div>
          <div class="feature-card">
            <span class="feature-icon">🔧</span>
            <h3>技术创新</h3>
            <p>独创"矿石流五环归一"模式，低品位矿石高效开发</p>
          </div>
          <div class="feature-card">
            <span class="feature-icon">🌍</span>
            <h3>全球布局</h3>
            <p>业务覆盖17个国家，30座大型矿业基地</p>
          </div>
          <div class="feature-card">
            <span class="feature-icon">🌱</span>
            <h3>绿色发展</h3>
            <p>2029年碳达峰，2050年碳中和，ESG评级AAA级</p>
          </div>
        </div>
      </div>
    </section>

    <!-- CTA Section -->
    <section class="cta">
      <div class="container">
        <h2>成为紫金矿业合作伙伴</h2>
        <p>携手共进，共创矿业发展新篇章</p>
        <div class="cta-buttons">
          <button class="btn btn-primary" @click="handleNavigate('about')">了解更多</button>
          <button class="btn btn-secondary" @click="handleNavigate('collection')">联系我们</button>
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped>
.home {
  font-family: 'PingFang SC', 'Microsoft YaHei', sans-serif;
}

/* Hero Section with Carousel */
.hero {
  position: relative;
  height: 550px;
  overflow: hidden;
}

.carousel {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
}

.carousel-slide {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  opacity: 0;
  transition: opacity 0.6s ease-in-out;
}

.carousel-slide.active {
  opacity: 1;
  z-index: 1;
}

.slide-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(to bottom, rgba(10, 22, 40, 0.7), rgba(30, 60, 114, 0.85));
}

.slide-content {
  position: relative;
  z-index: 2;
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
}

.slide-icon {
  font-size: 64px;
  margin-bottom: 20px;
  opacity: 0.9;
}

.slide-content h1 {
  font-size: 56px;
  font-weight: 700;
  color: #ffd700;
  margin-bottom: 16px;
  text-shadow: 0 2px 10px rgba(255, 215, 0, 0.3);
}

.carousel-indicators {
  position: absolute;
  bottom: 100px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 12px;
  z-index: 3;
}

.indicator {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.4);
  border: none;
  cursor: pointer;
  transition: all 0.3s ease;
}

.indicator:hover {
  background: rgba(255, 255, 255, 0.7);
}

.indicator.active {
  width: 32px;
  border-radius: 6px;
  background: #ffd700;
}

.carousel-arrow {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  width: 50px;
  height: 50px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.3);
  color: white;
  font-size: 28px;
  cursor: pointer;
  z-index: 3;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
}

.carousel-arrow:hover {
  background: rgba(255, 255, 255, 0.2);
  border-color: rgba(255, 255, 255, 0.5);
}

.carousel-arrow.prev {
  left: 30px;
}

.carousel-arrow.next {
  right: 30px;
}

.carousel-arrow span {
  line-height: 1;
}

/* Hero Stats */
.hero-stats {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  display: flex;
  justify-content: center;
  gap: 80px;
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  padding: 30px 20px;
  z-index: 4;
}

.hero-subtitle {
  font-size: 24px;
  color: rgba(255, 255, 255, 0.9);
  margin-bottom: 12px;
  font-weight: 500;
}

.hero-desc {
  font-size: 16px;
  color: rgba(255, 255, 255, 0.7);
  max-width: 600px;
  margin: 0 auto;
}

.hero-stats {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  display: flex;
  justify-content: center;
  gap: 80px;
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  padding: 30px 20px;
}

.hero-stat {
  text-align: center;
}

.hero-stat .stat-value {
  display: block;
  font-size: 36px;
  font-weight: 700;
  color: #ffd700;
}

.hero-stat .stat-label {
  display: block;
  font-size: 14px;
  color: rgba(255, 255, 255, 0.8);
  margin-top: 5px;
}

.hero-stat .stat-unit {
  font-size: 12px;
  color: rgba(255, 255, 255, 0.5);
}

/* Container */
.container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 20px;
}

/* Projects Section */
.projects {
  padding: 80px 0;
  background: #f8fafc;
}

.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 40px;
}

.section-title {
  font-size: 32px;
  font-weight: 700;
  color: #1e3c72;
}

.view-more {
  color: #667eea;
  font-size: 14px;
  text-decoration: none;
  transition: color 0.3s;
}

.view-more:hover {
  color: #764ba2;
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 30px;
}

.project-card {
  background: white;
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
  transition: all 0.3s ease;
}

.project-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 12px 30px rgba(0, 0, 0, 0.12);
}

.project-card.featured {
  background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
}

.project-card.featured .project-title,
.project-card.featured .project-subtitle,
.project-card.featured .project-desc,
.project-card.featured .project-date {
  color: white;
}

.project-card.featured .project-subtitle {
  color: rgba(255, 255, 255, 0.8);
}

.project-card.featured .project-desc {
  color: rgba(255, 255, 255, 0.7);
}

.project-card.featured .project-date {
  color: rgba(255, 255, 255, 0.6);
}

.project-image {
  height: 200px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #f0f4f8 0%, #e8ecf1 100%);
}

.project-card.featured .project-image {
  background: rgba(255, 255, 255, 0.1);
}

.image-icon {
  font-size: 64px;
}

.project-content {
  padding: 25px;
}

.project-title {
  font-size: 20px;
  font-weight: 600;
  color: #1e3c72;
  margin-bottom: 8px;
}

.project-subtitle {
  font-size: 14px;
  color: #667eea;
  margin-bottom: 12px;
  font-weight: 500;
}

.project-desc {
  font-size: 14px;
  color: #666;
  line-height: 1.6;
  margin-bottom: 15px;
}

.project-date {
  font-size: 12px;
  color: #999;
}

/* Dual Section */
.dual-section {
  padding: 80px 0;
  background: white;
}

.dual-section .container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 40px;
}

.section-subtitle {
  font-size: 14px;
  color: #667eea;
  margin-top: 8px;
}

/* Timeline Section */
.timeline-section {
  padding-right: 20px;
}

.timeline {
  position: relative;
  padding-left: 40px;
}

.timeline-item {
  position: relative;
  margin-bottom: 50px;
}

.timeline-item:last-child {
  margin-bottom: 0;
}

.timeline-line {
  position: absolute;
  left: -40px;
  top: 0;
  bottom: -50px;
  width: 2px;
}

.timeline-item:last-child .timeline-line {
  bottom: 0;
}

.timeline-dot {
  position: absolute;
  left: -9px;
  top: 2px;
  width: 18px;
  height: 18px;
  background: #ffd700;
  border-radius: 50%;
  border: 3px solid #1e3c72;
}

.timeline-connector {
  position: absolute;
  left: 0;
  top: 20px;
  bottom: 0;
  width: 2px;
  background: linear-gradient(to bottom, #667eea, #ddd);
}

.timeline-content {
  background: #f8fafc;
  padding: 25px;
  border-radius: 12px;
  border-left: 4px solid #667eea;
}

.milestone-icon {
  font-size: 24px;
  margin-bottom: 10px;
}

.milestone-year {
  display: inline-block;
  background: #1e3c72;
  color: white;
  padding: 4px 12px;
  border-radius: 4px;
  font-size: 12px;
  font-weight: 600;
  margin-bottom: 10px;
}

.milestone-title {
  font-size: 18px;
  font-weight: 600;
  color: #1e3c72;
  margin-bottom: 8px;
}

.milestone-desc {
  font-size: 14px;
  color: #666;
  line-height: 1.5;
}

/* Analytics Section */
.analytics-section {
  background: #f8fafc;
  border-radius: 16px;
  padding: 30px;
}

.analytics-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 25px;
}

.analytics-header h3 {
  font-size: 18px;
  font-weight: 600;
  color: #1e3c72;
}

.update-badge {
  background: #22c55e;
  color: white;
  padding: 4px 12px;
  border-radius: 20px;
  font-size: 12px;
  font-weight: 500;
}

/* Mini Stats */
.mini-stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 15px;
  margin-bottom: 25px;
}

.mini-stat-card {
  background: white;
  padding: 20px;
  border-radius: 10px;
  text-align: center;
}

.mini-stat-value {
  display: block;
  font-size: 24px;
  font-weight: 700;
  color: #667eea;
}

.mini-stat-label {
  font-size: 12px;
  color: #999;
}

/* Chart Card */
.chart-card {
  background: white;
  padding: 20px;
  border-radius: 10px;
  margin-bottom: 20px;
}

.chart-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.chart-title {
  font-size: 14px;
  color: #666;
}

.chart-growth {
  color: #22c55e;
  font-size: 14px;
  font-weight: 600;
}

.chart-content {
  height: 120px;
}

.bar-chart {
  display: flex;
  justify-content: space-around;
  align-items: flex-end;
  height: 100%;
}

.bar-wrapper {
  display: flex;
  flex-direction: column;
  align-items: center;
  height: 100%;
  width: 60px;
}

.bar {
  width: 30px;
  background: linear-gradient(180deg, #667eea 0%, #764ba2 100%);
  border-radius: 4px 4px 0 0;
  transition: height 0.5s ease;
}

.bar-label {
  font-size: 12px;
  color: #999;
  margin-top: 8px;
}

/* News Card */
.news-card {
  background: white;
  padding: 20px;
  border-radius: 10px;
}

.news-header h4 {
  font-size: 14px;
  font-weight: 600;
  color: #1e3c72;
  margin-bottom: 15px;
}

.news-list {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.news-item {
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.news-category {
  font-size: 11px;
  color: #667eea;
  font-weight: 500;
}

.news-title {
  font-size: 13px;
  color: #333;
  font-weight: 500;
}

.news-date {
  font-size: 11px;
  color: #999;
}

/* Features Section */
.features {
  padding: 80px 0;
  background: #f8fafc;
}

.features-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 30px;
}

.feature-card {
  background: white;
  padding: 30px;
  border-radius: 12px;
  text-align: center;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
  transition: all 0.3s ease;
}

.feature-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.12);
}

.feature-icon {
  font-size: 40px;
  margin-bottom: 15px;
}

.feature-card h3 {
  font-size: 18px;
  font-weight: 600;
  color: #1e3c72;
  margin-bottom: 12px;
}

.feature-card p {
  font-size: 14px;
  color: #666;
  line-height: 1.6;
}

/* CTA Section */
.cta {
  background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
  padding: 80px 20px;
  text-align: center;
}

.cta h2 {
  font-size: 32px;
  color: white;
  margin-bottom: 16px;
}

.cta p {
  font-size: 16px;
  color: rgba(255, 255, 255, 0.8);
  margin-bottom: 30px;
}

.cta-buttons {
  display: flex;
  gap: 20px;
  justify-content: center;
}

.btn {
  padding: 14px 32px;
  border-radius: 8px;
  font-size: 16px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s ease;
  border: none;
}

.btn-primary {
  background: #ffd700;
  color: #1e3c72;
}

.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(255, 215, 0, 0.3);
}

.btn-secondary {
  background: transparent;
  color: white;
  border: 2px solid white;
}

.btn-secondary:hover {
  background: white;
  color: #1e3c72;
}

/* Responsive */
@media (max-width: 1200px) {
  .dual-section .container {
    grid-template-columns: 1fr;
    gap: 40px;
  }
  
  .timeline-section {
    padding-right: 0;
  }
  
  .projects-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .features-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 768px) {
  .hero-text h1 {
    font-size: 36px;
  }
  
  .hero-subtitle {
    font-size: 18px;
  }
  
  .hero-stats {
    gap: 30px;
    padding: 20px;
  }
  
  .hero-stat .stat-value {
    font-size: 24px;
  }
  
  .section-title {
    font-size: 24px;
  }
  
  .projects-grid,
  .features-grid,
  .mini-stats {
    grid-template-columns: 1fr;
  }
  
  .cta-buttons {
    flex-direction: column;
    align-items: center;
  }
  
  .btn {
    width: 100%;
    max-width: 250px;
  }
}
</style>