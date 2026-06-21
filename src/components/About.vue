<template>
  <div class="about">
    <!-- Hero Section -->
    <div class="hero">
      <div class="container">
        <h1>{{ companyInfo.name }}</h1>
        <p class="subtitle">{{ companyInfo.mission }}</p>
      </div>
    </div>

    <!-- Company Introduction -->
    <section class="company-intro">
      <div class="container">
        <div class="intro-content">
          <div class="intro-text">
            <h2>{{ companyInfo.name }}</h2>
            <p class="english-name">{{ companyInfo.englishName }}</p>
            <p class="stock-code">{{ companyInfo.stockCode }}</p>
            <div class="info-grid">
              <div class="info-item">
                <span class="label">成立时间</span>
                <span class="value">{{ companyInfo.founded }}</span>
              </div>
              <div class="info-item">
                <span class="label">总部地址</span>
                <span class="value">{{ companyInfo.headquarters }}</span>
              </div>
              <div class="info-item">
                <span class="label">全球员工</span>
                <span class="value">{{ companyInfo.employees }}</span>
              </div>
              <div class="info-item">
                <span class="label">企业愿景</span>
                <span class="value">{{ companyInfo.vision }}</span>
              </div>
            </div>
            <p class="description">{{ companyInfo.description }}</p>
            <div class="core-stats">
              <div class="stat-item">
                <span class="stat-value">{{ companyInfo.revenue }}</span>
                <span class="stat-label">2025年营业收入</span>
              </div>
              <div class="stat-divider"></div>
              <div class="stat-item">
                <span class="stat-value">{{ companyInfo.netProfit }}</span>
                <span class="stat-label">2025年归母净利润</span>
              </div>
              <div class="stat-divider"></div>
              <div class="stat-item">
                <span class="stat-value">62%</span>
                <span class="stat-label">净利润同比增长</span>
              </div>
            </div>
          </div>
          <div class="intro-image">
            <div class="image-placeholder">
              <span class="icon">⛏️</span>
              <p>全球领先的矿业集团</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Development History -->
    <section class="history">
      <div class="container">
        <h2 class="section-title">发展历程：三次战略升级</h2>
        <p class="section-desc">紫金矿业的发展之路，是中国本土矿业企业技术突围、规模扩张、全球化布局的缩影，全程历经三大关键发展阶段</p>
        <div class="milestone-grid">
          <div class="milestone-card" v-for="(milestone, index) in milestones" :key="index">
            <span class="milestone-badge">{{ milestone.period }}</span>
            <h3>{{ milestone.title }}</h3>
            <p>{{ milestone.description }}</p>
            <div class="milestone-highlight">
              <span>🎯</span>
              <span>{{ milestone.achievement }}</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Core Business -->
    <section class="core-business">
      <div class="container">
        <h2 class="section-title">核心业务与资源储备</h2>
        <p class="section-desc">公司主营品类贴合全球新能源转型大势，构建金、铜、锂三驾马车核心业务体系</p>
        <div class="business-grid">
          <div class="business-card" v-for="(business, index) in coreBusiness" :key="index">
            <span class="business-icon">{{ business.icon }}</span>
            <h3>{{ business.name }}</h3>
            <div class="rankings">
              <span class="ranking" v-if="business.globalRank">全球第{{ business.globalRank }}</span>
              <span class="ranking domestic" v-if="business.domesticRank">国内第{{ business.domesticRank }}</span>
            </div>
            <p>{{ business.description }}</p>
            <div class="application">
              <span class="app-label">应用领域：</span>{{ business.application }}
            </div>
          </div>
        </div>
        <div class="resource-section">
          <h3 class="resource-title">全球顶级资源储备</h3>
          <p class="resource-desc">{{ resourceReserves.description }}</p>
          <div class="resource-grid">
            <div class="resource-card" v-for="(resource, index) in resourceReserves.resources" :key="index">
              <span class="resource-value">{{ resource.amount }}</span>
              <span class="resource-rank">{{ resource.name }} · {{ resource.rank }}</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Core Competitiveness -->
    <section class="core-values">
      <div class="container">
        <h2 class="section-title">核心竞争力：科技驱动</h2>
        <p class="section-desc">秉持"科技创造紫金"发展理念，独创"矿石流五环归一"特色矿业工程模式</p>
        <div class="values-grid">
          <div class="value-card" v-for="(value, index) in coreValues" :key="index">
            <span class="value-icon">{{ value.icon }}</span>
            <h3>{{ value.title }}</h3>
            <p>{{ value.description }}</p>
            <ul class="value-details">
              <li v-for="(detail, idx) in value.details" :key="idx">{{ detail }}</li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <!-- ESG Section -->
    <section class="esg-section">
      <div class="container">
        <h2 class="section-title">绿色低碳与ESG可持续发展</h2>
        <p class="section-desc">深度践行"绿水青山就是金山银山"理念，实行开采与生态修复同步推进</p>
        <div class="esg-content">
          <div class="carbon-targets">
            <h3>双碳战略规划</h3>
            <div class="target-grid">
              <div class="target-item" v-for="(target, index) in esgInfo.carbonTargets" :key="index">
                <span class="target-value">{{ target.value }}</span>
                <span class="target-label">{{ target.label }}</span>
              </div>
            </div>
          </div>
          <div class="esg-ratings">
            <h3>权威ESG评级</h3>
            <div class="ratings-grid">
              <div class="rating-card" v-for="(rating, index) in esgInfo.ratings" :key="index">
                <span class="rating-name">{{ rating.name }}</span>
                <span class="rating-level">{{ rating.level }}</span>
                <span class="rating-desc">{{ rating.description }}</span>
              </div>
            </div>
          </div>
        </div>
        <div class="esg-achievements">
          <h3>ESG成就</h3>
          <ul>
            <li v-for="(achievement, index) in esgInfo.achievements" :key="index">{{ achievement }}</li>
          </ul>
        </div>
      </div>
    </section>

    <!-- Social Responsibility -->
    <section class="social-section">
      <div class="container">
        <h2 class="section-title">社会责任与全球共建</h2>
        <p class="section-desc">坚持属地化共建，构建企业、员工、社区、合作伙伴多方共赢的发展共同体</p>
        <div class="social-stats">
          <div class="social-stat-item" v-for="(stat, index) in socialResponsibility.stats" :key="index">
            <span class="stat-value">{{ stat.value }}</span>
            <span class="stat-label">{{ stat.label }}</span>
          </div>
        </div>
        <div class="social-initiatives">
          <h3>公益项目</h3>
          <div class="initiatives-grid">
            <div class="initiative-card" v-for="(initiative, index) in socialResponsibility.initiatives" :key="index">
              <h4>{{ initiative.title }}</h4>
              <p>{{ initiative.description }}</p>
            </div>
          </div>
        </div>
        <div class="charity-award">
          <span class="award-icon">🏆</span>
          {{ socialResponsibility.charityAward }}
        </div>
      </div>
    </section>

    <!-- Future Strategy -->
    <section class="strategy-section">
      <div class="container">
        <h2 class="section-title">未来发展战略</h2>
        <p class="section-desc">立足全球能源转型大趋势，持续聚焦低碳矿物原料主业，稳步推进产能扩张与新能源资源布局</p>
        <div class="strategy-grid">
          <div class="strategy-card">
            <span class="strategy-year">2028年目标</span>
            <div class="strategy-targets">
              <div class="target-row" v-for="(target, index) in futureStrategy.targets2028" :key="index">
                <span class="target-metric">{{ target.metric }}</span>
                <span class="target-value">{{ target.value }}</span>
              </div>
              <p class="strategy-note">{{ futureStrategy.note2028 }}</p>
            </div>
          </div>
          <div class="strategy-card">
            <span class="strategy-year">2035年目标</span>
            <div class="strategy-targets">
              <div class="target-row" v-for="(target, index) in futureStrategy.targets2035" :key="index">
                <span class="target-metric">{{ target.metric }}</span>
                <span class="target-value">{{ target.value }}</span>
              </div>
              <p class="strategy-note">{{ futureStrategy.note2035 }}</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Honors -->
    <section class="honors-section">
      <div class="container">
        <h2 class="section-title">企业荣誉一览</h2>
        <div class="honors-grid">
          <div class="honor-card" v-for="(honor, index) in honors" :key="index">
            <span class="honor-title">{{ honor.title }}</span>
            <span class="honor-detail">{{ honor.detail }}</span>
          </div>
        </div>
      </div>
    </section>

    <!-- Global Presence -->
    <section class="global-presence">
      <div class="container">
        <h2 class="section-title">全球布局</h2>
        <p class="section-desc">紧跟国家"一带一路"倡议，开启全球化资源并购与矿山运营</p>
        <div class="presence-grid">
          <div class="presence-card">
            <h3>🌍 海外国家</h3>
            <div class="countries">业务覆盖海外{{ globalPresence.countries }}个国家</div>
            <div class="projects">
              <span class="number">{{ globalPresence.mines }}</span>
              <span class="label">大型矿业基地</span>
            </div>
            <span class="highlight">✓ 海外业务全面领先</span>
          </div>
          <div class="presence-card">
            <h3>🏭 国内布局</h3>
            <div class="countries">国内{{ globalPresence.domesticProvinces }}个省（自治区）</div>
            <div class="projects">
              <span class="number">双主线</span>
              <span class="label">黄金、铜金属</span>
            </div>
            <span class="highlight">✓ 国内行业龙头</span>
          </div>
          <div class="presence-card">
            <h3>📊 资源储量</h3>
            <div class="countries">铜资源量近1.1亿吨</div>
            <div class="projects">
              <span class="number">4610吨</span>
              <span class="label">黄金资源量</span>
            </div>
            <span class="highlight">✓ 全球前三梯队</span>
          </div>
          <div class="presence-card">
            <h3>💼 员工规模</h3>
            <div class="countries">全球员工超{{ globalPresence.employees }}</div>
            <div class="projects">
              <span class="number">96%</span>
              <span class="label">海外本地化用工率</span>
            </div>
            <span class="highlight">✓ 属地化共建</span>
          </div>
          <div class="presence-card">
            <h3>💰 经营业绩</h3>
            <div class="countries">2025年营收{{ globalPresence.revenue }}</div>
            <div class="projects">
              <span class="number">{{ globalPresence.profit }}</span>
              <span class="label">归母净利润</span>
            </div>
            <span class="highlight">✓ 全球行业领跑</span>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const companyInfo = ref({
  name: '紫金矿业集团股份有限公司',
  englishName: 'Zijin Mining Group Co., Ltd.',
  founded: '1993年',
  headquarters: '福建省龙岩市上杭县',
  stockCode: 'A股：601899.SH / H股：02899.HK',
  employees: '超6.6万人',
  revenue: '3491亿元',
  netProfit: '518亿元',
  description: '紫金矿业是总部坐落于福建龙岩上杭的国有控股大型跨国矿业集团，也是国内体量最大、全球排名前列的综合金属矿产开发企业。公司始创于1993年，2000年完成股份制改制，实现上海、香港两地整体上市，历经三十余年深耕矿业领域，从一座地方小型矿山，成长为比肩必和必拓、力拓的全球头部矿业巨头。',
  mission: '开发矿业、造福社会',
  vision: '打造绿色高技术超一流国际矿业集团'
})

const milestones = ref([
  {
    period: '1993-2000',
    title: '紫金山创业期（技术破局）',
    description: '依托发祥地紫金山金铜矿，自主攻克低品位、难处理金矿开采世界级技术难题，将原本无开采价值的贫矿，打造成为中国第一大金矿，彻底打破国外矿业技术垄断。',
    achievement: '奠定低成本核心竞争优势'
  },
  {
    period: '2000-2010',
    title: '全国扩张期（双线并行）',
    description: '立足福建，全面布局国内17个省（自治区），实现黄金、铜金属双主线同步发展，完善国内全产业链布局。',
    achievement: '坐稳国内黄金、铜矿行业龙头'
  },
  {
    period: '2010-至今',
    title: '全球布局期（跨国深耕）',
    description: '紧跟国家"一带一路"倡议，开启全球化资源并购与矿山运营，目前业务覆盖海外17个国家，建成超30座大型矿业基地。',
    achievement: '海外业务全面超越国内'
  }
])

const coreBusiness = ref([
  {
    name: '矿产黄金',
    icon: '🥇',
    globalRank: '5',
    domesticRank: '1',
    description: '全球核心黄金供应商，产量稳居国内第一',
    application: '珠宝消费、投资储备'
  },
  {
    name: '矿产铜',
    icon: '🟤',
    globalRank: '4',
    domesticRank: '1',
    description: '适配全球电网建设、新能源储能刚需',
    application: '电网基建、新能源储能'
  },
  {
    name: '碳酸锂',
    icon: '⚡',
    description: '重点布局新能源赛道，快速扩产抢占动力电池上游资源风口',
    application: '新能源动力电池'
  },
  {
    name: '其他金属',
    icon: '🔩',
    description: '矿产锌、矿产钼产量均位居全球前列',
    application: '电子制造、高端装备'
  }
])

const resourceReserves = ref({
  description: '坚持自主勘探+逆周期并购双轮驱动，低成本锁定海量优质矿产资源，是中国控制金属矿产资源最多的企业。超半数资源通过自主勘查获取，资源获取成本远低于全球行业平均水平。',
  resources: [
    { name: '铜', amount: '1.1亿吨', rank: '全球前三' },
    { name: '黄金', amount: '4610吨', rank: '全球前三' },
    { name: '锂', amount: '1883万吨', rank: '全球前十' },
    { name: '锌、钼', amount: '全球前列', rank: '全球前三' }
  ]
})

const coreValues = ref([
  {
    icon: '🔬',
    title: '科技创造紫金',
    description: '将科技创新视为核心发展内核',
    details: ['全流程自主勘查能力', '自主设计与建设能力', '智能化运维体系']
  },
  {
    icon: '🔄',
    title: '矿石流五环归一',
    description: '独创特色矿业工程模式',
    details: ['地质勘探', '采矿', '选矿', '冶炼', '环保一体化']
  },
  {
    icon: '💎',
    title: '矿山盘活能力',
    description: '低品位难利用矿山高效开发',
    details: ['亏损矿山快速扭亏', '提供可复制中国方案', '数字化赋能传统矿业']
  },
  {
    icon: '🌱',
    title: '可持续发展',
    description: '绿色矿山建设引领者',
    details: ['开采与生态修复同步', '废水固废近零排放', '行业最高环保标准']
  }
])

const esgInfo = ref({
  carbonTargets: [
    { value: '2029', label: '碳达峰' },
    { value: '2050', label: '碳中和' },
    { value: '-38%', label: '单位碳排放下降' }
  ],
  ratings: [
    { name: 'Wind ESG', level: 'AAA', description: '最高评级' },
    { name: '恒生可持续', level: 'A', description: '指数A级' },
    { name: 'CDP气候', level: 'B', description: '变化评级' }
  ],
  achievements: [
    '国内金属行业首份TCFD框架气候变化行动方案',
    '连续多年入选福布斯中国ESG 50强',
    '主力矿山实现废水、固废近零排放',
    '执行全球最高环保排放标准'
  ]
})

const socialResponsibility = ref({
  stats: [
    { value: '6.6万+', label: '全球员工' },
    { value: '96%', label: '海外本地化用工率' },
    { value: '10万+', label: '间接保障就业家庭' },
    { value: '1091亿元', label: '2025年社会贡献值' }
  ],
  initiatives: [
    { title: '助学项目', description: '在全球各矿区开展教育援助，支持当地教育事业发展' },
    { title: '医疗支援', description: '提供医疗设施和服务，改善当地医疗条件' },
    { title: '基础设施援建', description: '建设道路、桥梁等基础设施，助力社区发展' },
    { title: '社区共建', description: '与当地社区建立长期合作，实现共同发展' }
  ],
  charityAward: '四次荣获中华慈善奖'
})

const futureStrategy = ref({
  targets2028: [
    { metric: '矿产铜产能', value: '150-160万吨' },
    { metric: '矿产金', value: '100-110吨' },
    { metric: '当量碳酸锂', value: '25-30万吨' }
  ],
  note2028: '核心经营指标全面跻身全球矿业前三',
  targets2035: [
    { metric: '核心产能', value: '冲击全球第一' },
    { metric: '锂生产', value: '全球领先' },
    { metric: '钼生产', value: '全球领先' }
  ],
  note2035: '打造绿色高技术超一流国际矿业集团'
})

const honors = ref([
  { title: '福布斯全球上市公司2000强', detail: '全球黄金企业第1位' },
  { title: '福布斯全球上市公司2000强', detail: '全球金属矿企第4位' },
  { title: '财富世界500强', detail: '全球金属矿企净资产收益率第1' },
  { title: '福布斯中国ESG 50强', detail: '连续多年入选' },
  { title: 'Wind ESG评级', detail: '最高AAA级' },
  { title: '中华慈善奖', detail: '四次荣获' }
])

const globalPresence = ref({
  countries: 17,
  mines: 30,
  domesticProvinces: 17,
  employees: '6.6万人',
  revenue: '3491亿元',
  profit: '518亿元'
})
</script>

<style scoped>
.about {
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

/* Company Introduction */
.company-intro {
  padding: 80px 0;
  background: white;
}

.intro-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: flex-start;
}

.intro-text h2 {
  font-size: 32px;
  color: #1e3c72;
  margin-bottom: 8px;
}

.english-name {
  color: #666;
  font-size: 16px;
  margin-bottom: 8px;
}

.stock-code {
  color: #667eea;
  font-size: 14px;
  margin-bottom: 24px;
  font-weight: 500;
}

.info-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 15px;
  margin-bottom: 24px;
}

.info-item {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.info-item .label {
  font-size: 13px;
  color: #999;
}

.info-item .value {
  font-size: 15px;
  color: #333;
  font-weight: 500;
}

.description {
  color: #555;
  line-height: 1.8;
  margin-bottom: 30px;
}

.core-stats {
  display: flex;
  align-items: center;
  gap: 30px;
  background: #f8fafc;
  padding: 25px 30px;
  border-radius: 12px;
}

.stat-item {
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.stat-item .stat-value {
  font-size: 28px;
  font-weight: 700;
  color: #667eea;
}

.stat-item .stat-label {
  font-size: 14px;
  color: #999;
}

.stat-divider {
  width: 1px;
  height: 50px;
  background: #ddd;
}

.intro-image {
  display: flex;
  justify-content: center;
}

.image-placeholder {
  width: 400px;
  height: 300px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 12px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: white;
  text-align: center;
  padding: 20px;
}

.image-placeholder .icon {
  font-size: 80px;
  margin-bottom: 16px;
}

.image-placeholder p {
  font-size: 16px;
  line-height: 1.5;
}

.section-title {
  text-align: center;
  font-size: 32px;
  color: #1e3c72;
  margin-bottom: 20px;
}

.section-desc {
  text-align: center;
  color: #666;
  font-size: 16px;
  margin-bottom: 40px;
  max-width: 1000px;
  margin-left: auto;
  margin-right: auto;
}

/* Development History */
.history {
  padding: 80px 0;
  background: white;
}

.milestone-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 30px;
}

.milestone-card {
  background: #f8fafc;
  padding: 35px;
  border-radius: 12px;
  border-left: 4px solid #667eea;
  transition: all 0.3s ease;
}

.milestone-card:hover {
  background: white;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.1);
}

.milestone-badge {
  display: inline-block;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 8px 16px;
  border-radius: 20px;
  font-size: 13px;
  font-weight: 600;
  margin-bottom: 20px;
}

.milestone-card h3 {
  font-size: 20px;
  color: #1e3c72;
  margin-bottom: 15px;
}

.milestone-card p {
  color: #666;
  font-size: 14px;
  line-height: 1.7;
  margin-bottom: 20px;
}

.milestone-highlight {
  display: flex;
  align-items: center;
  gap: 8px;
  color: #667eea;
  font-weight: 600;
  font-size: 14px;
}

/* Core Business */
.core-business {
  padding: 80px 0;
}

.business-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 25px;
  margin-bottom: 50px;
}

.business-card {
  background: white;
  padding: 30px;
  border-radius: 12px;
  text-align: center;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
  transition: all 0.3s ease;
}

.business-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 30px rgba(0, 0, 0, 0.12);
}

.business-icon {
  font-size: 48px;
  margin-bottom: 15px;
}

.business-card h3 {
  font-size: 18px;
  color: #1e3c72;
  margin-bottom: 12px;
}

.rankings {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin-bottom: 15px;
}

.ranking {
  background: #f8fafc;
  padding: 5px 12px;
  border-radius: 15px;
  font-size: 12px;
  color: #667eea;
  font-weight: 500;
}

.ranking.domestic {
  background: #e8f5e9;
  color: #2e7d32;
}

.business-card p {
  color: #666;
  font-size: 14px;
  line-height: 1.6;
  margin-bottom: 15px;
}

.application {
  background: #fff9e6;
  padding: 12px;
  border-radius: 8px;
  font-size: 13px;
  color: #e65100;
}

.app-label {
  font-weight: 600;
}

.resource-section {
  background: white;
  padding: 40px;
  border-radius: 12px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
}

.resource-title {
  font-size: 24px;
  color: #1e3c72;
  margin-bottom: 15px;
}

.resource-desc {
  color: #666;
  font-size: 15px;
  line-height: 1.6;
  margin-bottom: 30px;
}

.resource-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
}

.resource-card {
  background: linear-gradient(135deg, #f8f9ff 0%, #e8ecf1 100%);
  padding: 25px;
  border-radius: 10px;
  text-align: center;
}

.resource-value {
  font-size: 24px;
  font-weight: 700;
  color: #667eea;
  margin-bottom: 8px;
}

.resource-rank {
  font-size: 13px;
  color: #666;
}

/* Core Values */
.core-values {
  padding: 80px 0;
  background: white;
}

.values-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 30px;
}

.value-card {
  background: #f8fafc;
  padding: 30px;
  border-radius: 12px;
  text-align: center;
}

.value-icon {
  font-size: 56px;
  margin-bottom: 20px;
}

.value-card h3 {
  font-size: 20px;
  color: #1e3c72;
  margin-bottom: 12px;
}

.value-card p {
  color: #666;
  font-size: 14px;
  line-height: 1.6;
  margin-bottom: 15px;
}

.value-details {
  list-style: none;
  padding: 0;
  margin: 0;
}

.value-details li {
  padding: 8px 0;
  font-size: 13px;
  color: #666;
  border-top: 1px solid #eee;
}

.value-details li:first-child {
  border-top: none;
}

/* ESG Section */
.esg-section {
  padding: 80px 0;
  background: linear-gradient(135deg, #f0f9ff 0%, #e0f2fe 100%);
}

.esg-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px;
  margin-bottom: 40px;
}

.carbon-targets,
.esg-ratings {
  background: white;
  padding: 35px;
  border-radius: 12px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
}

.carbon-targets h3,
.esg-ratings h3 {
  font-size: 20px;
  color: #1e3c72;
  margin-bottom: 25px;
}

.target-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.target-item {
  text-align: center;
}

.target-value {
  font-size: 36px;
  font-weight: 700;
  color: #0284c7;
  display: block;
}

.target-label {
  font-size: 13px;
  color: #666;
  margin-top: 5px;
}

.ratings-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 15px;
}

.rating-card {
  background: #f8fafc;
  padding: 20px;
  border-radius: 10px;
  text-align: center;
}

.rating-name {
  font-size: 12px;
  color: #999;
  display: block;
  margin-bottom: 8px;
}

.rating-level {
  font-size: 24px;
  font-weight: 700;
  color: #22c55e;
  display: block;
  margin-bottom: 5px;
}

.rating-desc {
  font-size: 11px;
  color: #666;
}

.esg-achievements {
  background: white;
  padding: 35px;
  border-radius: 12px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
}

.esg-achievements h3 {
  font-size: 20px;
  color: #1e3c72;
  margin-bottom: 20px;
}

.esg-achievements ul {
  list-style: none;
  padding: 0;
  margin: 0;
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 15px;
}

.esg-achievements li {
  padding: 15px 20px;
  background: #f8fafc;
  border-radius: 8px;
  color: #555;
  font-size: 14px;
  position: relative;
  padding-left: 35px;
}

.esg-achievements li::before {
  content: '✓';
  position: absolute;
  left: 15px;
  color: #22c55e;
  font-weight: bold;
}

/* Social Responsibility */
.social-section {
  padding: 80px 0;
  background: white;
}

.social-stats {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
  margin-bottom: 50px;
}

.social-stat-item {
  background: linear-gradient(135deg, #fef3c7 0%, #fde68a 100%);
  padding: 30px;
  border-radius: 12px;
  text-align: center;
}

.social-stat-item .stat-value {
  font-size: 32px;
  font-weight: 700;
  color: #b45309;
  display: block;
  margin-bottom: 8px;
}

.social-stat-item .stat-label {
  font-size: 14px;
  color: #92400e;
}

.social-initiatives {
  margin-bottom: 30px;
}

.social-initiatives h3 {
  font-size: 20px;
  color: #1e3c72;
  margin-bottom: 20px;
  text-align: center;
}

.initiatives-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
}

.initiative-card {
  background: #f8fafc;
  padding: 25px;
  border-radius: 10px;
}

.initiative-card h4 {
  font-size: 16px;
  color: #1e3c72;
  margin-bottom: 10px;
}

.initiative-card p {
  color: #666;
  font-size: 13px;
  line-height: 1.6;
}

.charity-award {
  text-align: center;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 20px;
  border-radius: 10px;
  font-weight: 600;
  font-size: 16px;
}

.award-icon {
  margin-right: 10px;
}

/* Future Strategy */
.strategy-section {
  padding: 80px 0;
  background: linear-gradient(135deg, #f0fdf4 0%, #dcfce7 100%);
}

.strategy-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 30px;
}

.strategy-card {
  background: white;
  padding: 35px;
  border-radius: 12px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
}

.strategy-year {
  background: linear-gradient(135deg, #22c55e 0%, #16a34a 100%);
  color: white;
  padding: 10px 20px;
  border-radius: 20px;
  font-weight: 600;
  font-size: 16px;
  margin-bottom: 25px;
  display: inline-block;
}

.strategy-targets {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.target-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 20px;
  background: #f8fafc;
  border-radius: 8px;
}

.target-metric {
  color: #555;
  font-size: 14px;
}

.target-row .target-value {
  font-weight: 600;
  color: #1e3c72;
}

.strategy-note {
  background: #dcfce7;
  padding: 15px;
  border-radius: 8px;
  font-size: 14px;
  color: #166534;
  margin-top: 10px;
}

/* Honors Section */
.honors-section {
  padding: 80px 0;
  background: white;
}

.honors-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 25px;
}

.honor-card {
  background: linear-gradient(135deg, #f8f9ff 0%, #e8ecf1 100%);
  padding: 25px;
  border-radius: 10px;
  text-align: center;
  transition: all 0.3s ease;
}

.honor-card:hover {
  transform: translateY(-3px);
}

.honor-title {
  font-size: 15px;
  font-weight: 600;
  color: #1e3c72;
  display: block;
  margin-bottom: 10px;
}

.honor-detail {
  font-size: 13px;
  color: #667eea;
}

/* Global Presence */
.global-presence {
  padding: 80px 0;
}

.presence-grid {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 20px;
}

.presence-card {
  background: white;
  padding: 24px;
  border-radius: 12px;
  text-align: center;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
}

.presence-card h3 {
  font-size: 18px;
  color: #667eea;
  margin-bottom: 12px;
}

.countries {
  font-size: 13px;
  color: #666;
  margin-bottom: 16px;
  line-height: 1.5;
}

.projects .number {
  font-size: 32px;
  font-weight: 700;
  color: #1e3c72;
}

.projects .label {
  font-size: 14px;
  color: #999;
}

.presence-card .highlight {
  font-size: 12px;
  color: #22c55e;
  font-weight: 500;
  margin-top: 10px;
}

/* Responsive */
@media (max-width: 1200px) {
  .intro-content {
    grid-template-columns: 1fr;
    gap: 40px;
  }
  
  .info-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .milestone-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .business-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .resource-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .values-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .social-stats {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .initiatives-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .honors-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .presence-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media (max-width: 768px) {
  .hero h1 {
    font-size: 32px;
  }
  
  .section-title {
    font-size: 24px;
  }
  
  .core-stats {
    flex-direction: column;
    gap: 20px;
  }
  
  .stat-divider {
    width: 100%;
    height: 1px;
  }
  
  .milestone-grid,
  .business-grid,
  .resource-grid,
  .values-grid,
  .esg-content,
  .social-stats,
  .initiatives-grid,
  .strategy-grid,
  .honors-grid,
  .presence-grid {
    grid-template-columns: 1fr;
  }
  
  .esg-achievements ul {
    grid-template-columns: 1fr;
  }
}
</style>