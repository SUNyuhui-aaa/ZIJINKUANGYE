<script setup>
import { ref, computed } from 'vue'

const searchQuery = ref('')
const selectedType = ref('')
const selectedCountry = ref('')
const selectedLanguage = ref('')
const sortBy = ref('date')
const currentPage = ref(1)
const itemsPerPage = 10

const documents = ref([
  {
    id: 1,
    title: '欧盟ESG信息披露新规',
    type: '法律法规',
    country: '欧洲',
    language: '英文',
    publishDate: '2026-06-10',
    effectiveDate: '2026-07-01',
    source: '欧盟委员会',
    keywords: ['ESG', '信息披露', '可持续发展'],
    summary: '欧盟委员会发布新的ESG信息披露规定，要求大型企业定期披露环境、社会和治理相关信息。'
  },
  {
    id: 2,
    title: '澳大利亚矿业环保法规更新',
    type: '政策文件',
    country: '澳大利亚',
    language: '英文',
    publishDate: '2026-06-09',
    effectiveDate: '2026-08-01',
    source: '澳大利亚环境部',
    keywords: ['环保', '矿业', '排放标准'],
    summary: '澳大利亚更新矿业环保法规，提高排放标准，加强环境监测要求。'
  },
  {
    id: 3,
    title: '刚果(金)采矿许可证新政策',
    type: '政策文件',
    country: '刚果(金)',
    language: '法语',
    publishDate: '2026-06-08',
    effectiveDate: '2026-06-15',
    source: '刚果(金)矿业部',
    keywords: ['采矿许可', '政策调整', '审批流程'],
    summary: '刚果(金)发布采矿许可证新政策，简化审批流程，提高透明度。'
  },
  {
    id: 4,
    title: '秘鲁矿业税收政策调整',
    type: '法律法规',
    country: '秘鲁',
    language: '西班牙语',
    publishDate: '2026-06-07',
    effectiveDate: '2026-09-01',
    source: '秘鲁财政部',
    keywords: ['税收', '矿业', '优惠政策'],
    summary: '秘鲁调整矿业税收政策，提供更多税收优惠以吸引外国投资。'
  },
  {
    id: 5,
    title: '加拿大矿业安全标准',
    type: '行业标准',
    country: '加拿大',
    language: '英文',
    publishDate: '2026-06-06',
    effectiveDate: '2026-10-01',
    source: '加拿大矿业协会',
    keywords: ['安全标准', '矿业', '职业健康'],
    summary: '加拿大发布新的矿业安全标准，加强职业健康和安全保护措施。'
  },
  {
    id: 6,
    title: '俄罗斯矿产资源开发法修订',
    type: '法律法规',
    country: '俄罗斯',
    language: '俄语',
    publishDate: '2026-06-05',
    effectiveDate: '2026-12-01',
    source: '俄罗斯自然资源部',
    keywords: ['矿产资源', '开发许可', '法律修订'],
    summary: '俄罗斯修订矿产资源开发法，调整开发许可条件和环境保护要求。'
  },
  {
    id: 7,
    title: '塞尔维亚矿业投资指南',
    type: '合规指南',
    country: '塞尔维亚',
    language: '英文',
    publishDate: '2026-06-04',
    effectiveDate: '2026-06-04',
    source: '塞尔维亚投资促进局',
    keywords: ['投资指南', '矿业', '投资环境'],
    summary: '塞尔维亚发布矿业投资指南，介绍投资环境、政策优惠和审批流程。'
  },
  {
    id: 8,
    title: '哥伦比亚环境保护法规（2201/2026号决议）- 矿业项目环评特别规定',
    type: '法律法规',
    country: '哥伦比亚',
    language: '西班牙语',
    publishDate: '2026-06-03',
    effectiveDate: '2026-09-01',
    source: '哥伦比亚环境与可持续发展部',
    keywords: ['环境保护', '环境影响评价', '矿业', '生物多样性', '原住民权益'],
    summary: '哥伦比亚发布环境保护法规，对矿业项目环境影响评价程序进行修订，新增生物多样性影响评估要求、原住民社区协商程序和气候变化风险披露要求，强化项目环境监测和违规处罚机制。',
    downloadCount: 523,
    viewCount: 2340
  },
  {
    id: 9,
    title: '中国境外矿业投资合规指引（2026年修订版）',
    type: '合规指南',
    country: '中国',
    language: '中文',
    publishDate: '2026-06-02',
    effectiveDate: '2026-06-02',
    source: '中国商务部/自然资源部',
    keywords: ['境外投资', '矿业', '合规指引', '审批备案', '风险防控'],
    summary: '商务部联合自然资源部发布境外矿业投资合规指引修订版，更新境外投资审批备案程序、国内监管要求、东道国法律风险提示和跨境资金流动合规要点，为中国矿业企业海外投资提供全面指导。',
    downloadCount: 2156,
    viewCount: 8560
  },
  {
    id: 10,
    title: '南非矿业劳工保护条例（2026年修正版）与黑人经济赋权政策',
    type: '政策文件',
    country: '南非',
    language: '英文',
    publishDate: '2026-06-01',
    effectiveDate: '2026-07-15',
    source: '南非劳工部/矿业部',
    keywords: ['劳工保护', '矿业', '最低工资', '黑人经济赋权', '职业技能培训'],
    summary: '南非发布矿业劳工保护条例修正版，提高最低工资标准，加强劳工权益保护，更新黑人经济赋权（BEE）要求，包括本地采购比例、股权分配和管理层多元化等具体指标。',
    downloadCount: 678,
    viewCount: 2890
  },
  {
    id: 11,
    title: '塔吉克斯坦矿业投资法律框架与外商投资保护协定（2026年指南）',
    type: '合规指南',
    country: '塔吉克斯坦',
    language: '俄语',
    publishDate: '2026-05-30',
    effectiveDate: '2026-05-30',
    source: '塔吉克斯坦投资与国有资产管理委员会',
    keywords: ['投资保护', '矿业法', '外商投资', '税收优惠', '争端解决'],
    summary: '塔吉克斯坦发布矿业投资法律框架指南，详细说明外商投资保护法律、矿业许可证制度、税收优惠政策和争端解决机制，涵盖与中国的双边投资保护协定条款和实际申请案例。',
    downloadCount: 234,
    viewCount: 1120
  },
  {
    id: 12,
    title: '巴布亚新几内亚矿业法案2026年修正案（资源分成与当地权益保护）',
    type: '法律法规',
    country: '巴布亚新几内亚',
    language: '英文',
    publishDate: '2026-05-28',
    effectiveDate: '2026-08-01',
    source: '巴布亚新几内亚矿业部',
    keywords: ['资源分成', '当地权益', '矿业法案', '利润分配', '社区发展基金'],
    summary: '巴布亚新几内亚修订矿业法案，更新矿产资源开发利润分成比例要求，当地社区土地权益保护规定和政府参股比例调整，明确矿业项目对当地经济贡献评估标准和社区发展基金使用管理要求。',
    downloadCount: 389,
    viewCount: 1760
  }
])

const documentTypes = ['法律法规', '政策文件', '行业标准', '合规指南', '监管通知']
const countries = ['中国', '澳大利亚', '加拿大', '秘鲁', '刚果(金)', '哥伦比亚', '俄罗斯', '塞尔维亚', '欧洲', '南非']
const languages = ['中文', '英文', '西班牙语', '法语', '俄语']

const filteredDocuments = computed(() => {
  let result = documents.value

  // 搜索过滤
  if (searchQuery.value) {
    const query = searchQuery.value.toLowerCase()
    result = result.filter(doc => 
      doc.title.toLowerCase().includes(query) ||
      doc.keywords.some(k => k.toLowerCase().includes(query)) ||
      doc.summary.toLowerCase().includes(query)
    )
  }

  // 类型过滤
  if (selectedType.value) {
    result = result.filter(doc => doc.type === selectedType.value)
  }

  // 国家过滤
  if (selectedCountry.value) {
    result = result.filter(doc => doc.country === selectedCountry.value)
  }

  // 语言过滤
  if (selectedLanguage.value) {
    result = result.filter(doc => doc.language === selectedLanguage.value)
  }

  // 排序
  if (sortBy.value === 'date') {
    result = [...result].sort((a, b) => new Date(b.publishDate) - new Date(a.publishDate))
  } else if (sortBy.value === 'title') {
    result = [...result].sort((a, b) => a.title.localeCompare(b.title))
  }

  return result
})

const paginatedDocuments = computed(() => {
  const start = (currentPage.value - 1) * itemsPerPage
  const end = start + itemsPerPage
  return filteredDocuments.value.slice(start, end)
})

const totalPages = computed(() => {
  return Math.ceil(filteredDocuments.value.length / itemsPerPage)
})

const goToPage = (page) => {
  currentPage.value = page
}

const clearFilters = () => {
  searchQuery.value = ''
  selectedType.value = ''
  selectedCountry.value = ''
  selectedLanguage.value = ''
  currentPage.value = 1
}

const viewDocument = (doc) => {
  alert(`查看文档：${doc.title}\n\n摘要：${doc.summary}`)
}
</script>

<template>
  <div class="documents">
    <div class="container">
      <div class="page-header">
        <h1>文档展示</h1>
        <p>浏览和搜索跨境合规文档</p>
      </div>

      <!-- 合规数据可视化驾驶舱 -->
      <div class="dashboard">
        <div class="dashboard-header">
          <h2>合规数据可视化驾驶舱</h2>
          <p>通过图形化界面多维度分析合规文档、风险主题类别、业务生命周期、地域分布等视角进行合规风险识别与联动分析</p>
        </div>
        
        <!-- 统计卡片 -->
        <div class="stats-grid">
          <div class="stat-card">
            <div class="stat-value">30</div>
            <div class="stat-label">已接收文档（篇）</div>
            <div class="stat-trend">今日新增 5 篇</div>
          </div>
          <div class="stat-card">
            <div class="stat-value">90%</div>
            <div class="stat-label">审核通过率</div>
            <div class="stat-trend">较上月提升 5%</div>
          </div>
          <div class="stat-card">
            <div class="stat-value">29</div>
            <div class="stat-label">合规主题类型（个）</div>
            <div class="stat-trend">新增主题 3 个</div>
          </div>
        </div>

        <!-- 图表区域 -->
        <div class="charts-grid">
          <!-- 合规主题类别分析 -->
          <div class="chart-card">
            <div class="chart-header">
              <h3>合规主题类别分布</h3>
            </div>
            <div class="chart-content">
              <div class="pie-chart">
                <svg viewBox="0 0 200 200">
                  <circle cx="100" cy="100" r="70" fill="none" stroke="#1a1a2e" stroke-width="30"/>
                  <circle cx="100" cy="100" r="70" fill="none" stroke="#ffd700" stroke-width="30" stroke-dasharray="132 440" transform="rotate(-90 100 100)"/>
                  <circle cx="100" cy="100" r="70" fill="none" stroke="#ff6b6b" stroke-width="30" stroke-dasharray="88 440" transform="rotate(36 100 100)"/>
                  <circle cx="100" cy="100" r="70" fill="none" stroke="#4ecdc4" stroke-width="30" stroke-dasharray="66 440" transform="rotate(108 100 100)"/>
                  <circle cx="100" cy="100" r="70" fill="none" stroke="#45b7d1" stroke-width="30" stroke-dasharray="44 440" transform="rotate(162 100 100)"/>
                  <circle cx="100" cy="100" r="70" fill="none" stroke="#96ceb4" stroke-width="30" stroke-dasharray="44 440" transform="rotate(207 100 100)"/>
                  <circle cx="100" cy="100" r="70" fill="none" stroke="#ffeaa7" stroke-width="30" stroke-dasharray="22 440" transform="rotate(243 100 100)"/>
                  <circle cx="100" cy="100" r="50" fill="#1a1a2e"/>
                </svg>
              </div>
              <div class="legend">
                <div class="legend-item"><span class="legend-color" style="background:#ffd700"></span><span>ESG披露</span><span class="legend-value">30%</span></div>
                <div class="legend-item"><span class="legend-color" style="background:#ff6b6b"></span><span>环保法规</span><span class="legend-value">20%</span></div>
                <div class="legend-item"><span class="legend-color" style="background:#4ecdc4"></span><span>税务合规</span><span class="legend-value">15%</span></div>
                <div class="legend-item"><span class="legend-color" style="background:#45b7d1"></span><span>劳动法规</span><span class="legend-value">10%</span></div>
                <div class="legend-item"><span class="legend-color" style="background:#96ceb4"></span><span>投资审批</span><span class="legend-value">10%</span></div>
                <div class="legend-item"><span class="legend-color" style="background:#ffeaa7"></span><span>其他</span><span class="legend-value">15%</span></div>
              </div>
            </div>
          </div>

          <!-- 业务环节关联度分析 -->
          <div class="chart-card">
            <div class="chart-header">
              <h3>业务环节关联度分析</h3>
            </div>
            <div class="chart-content">
              <div class="bar-chart-horizontal">
                <div class="bar-item"><span class="bar-label">投资决策</span><div class="bar" style="width:95%"></div><span class="bar-value">95%</span></div>
                <div class="bar-item"><span class="bar-label">项目审批</span><div class="bar" style="width:85%"></div><span class="bar-value">85%</span></div>
                <div class="bar-item"><span class="bar-label">运营管理</span><div class="bar" style="width:78%"></div><span class="bar-value">78%</span></div>
                <div class="bar-item"><span class="bar-label">环境评估</span><div class="bar" style="width:70%"></div><span class="bar-value">70%</span></div>
                <div class="bar-item"><span class="bar-label">合规审计</span><div class="bar" style="width:62%"></div><span class="bar-value">62%</span></div>
                <div class="bar-item"><span class="bar-label">风险管理</span><div class="bar" style="width:55%"></div><span class="bar-value">55%</span></div>
                <div class="bar-item"><span class="bar-label">供应链管理</span><div class="bar" style="width:48%"></div><span class="bar-value">48%</span></div>
                <div class="bar-item"><span class="bar-label">财务管理</span><div class="bar" style="width:40%"></div><span class="bar-value">40%</span></div>
              </div>
            </div>
          </div>

          <!-- 风险识别维度对比 -->
          <div class="chart-card">
            <div class="chart-header">
              <h3>风险识别维度对比</h3>
            </div>
            <div class="chart-content">
              <div class="radar-chart">
                <svg viewBox="0 0 200 200">
                  <polygon points="100,20 162,55 162,145 100,180 38,145 38,55" fill="none" stroke="#333" stroke-width="1"/>
                  <polygon points="100,45 140,72 140,128 100,155 60,128 60,72" fill="none" stroke="#333" stroke-width="1"/>
                  <polygon points="100,70 120,86 120,114 100,130 80,114 80,86" fill="none" stroke="#333" stroke-width="1"/>
                  <line x1="100" y1="20" x2="100" y2="180" stroke="#333" stroke-width="1"/>
                  <line x1="38" y1="55" x2="162" y2="145" stroke="#333" stroke-width="1"/>
                  <line x1="38" y1="145" x2="162" y2="55" stroke="#333" stroke-width="1"/>
                  <polygon points="100,30 150,65 145,135 100,170 55,135 50,65" fill="rgba(255,215,0,0.2)" stroke="#ffd700" stroke-width="2"/>
                  <circle cx="100" cy="30" r="3" fill="#ffd700"/>
                  <circle cx="150" cy="65" r="3" fill="#ffd700"/>
                  <circle cx="145" cy="135" r="3" fill="#ffd700"/>
                  <circle cx="100" cy="170" r="3" fill="#ffd700"/>
                  <circle cx="55" cy="135" r="3" fill="#ffd700"/>
                  <circle cx="50" cy="65" r="3" fill="#ffd700"/>
                </svg>
              </div>
              <div class="radar-labels">
                <span>政策合规</span>
                <span>环境影响</span>
                <span>社会责任</span>
                <span>财务风险</span>
                <span>法律风险</span>
                <span>运营风险</span>
              </div>
            </div>
          </div>

          <!-- 平台合规风险趋势 -->
          <div class="chart-card">
            <div class="chart-header">
              <h3>平台合规风险概率</h3>
            </div>
            <div class="chart-content">
              <div class="gauge-chart">
                <svg viewBox="0 0 200 120">
                  <path d="M 20 100 A 80 80 0 0 1 180 100" fill="none" stroke="#2a2a4a" stroke-width="15" stroke-linecap="round"/>
                  <path d="M 20 100 A 80 80 0 0 1 56 100" fill="none" stroke="#ff6b6b" stroke-width="15" stroke-linecap="round"/>
                  <path d="M 56 100 A 80 80 0 0 1 92 100" fill="none" stroke="#ffd700" stroke-width="15" stroke-linecap="round"/>
                  <path d="M 92 100 A 80 80 0 0 1 110 100" fill="none" stroke="#4ecdc4" stroke-width="15" stroke-linecap="round"/>
                  <line x1="100" y1="100" x2="88" y2="35" stroke="#ffd700" stroke-width="3" stroke-linecap="round"/>
                  <circle cx="100" cy="100" r="8" fill="#ffd700"/>
                  <text x="100" y="130" text-anchor="middle" fill="#ffd700" font-size="32" font-weight="bold">10%</text>
                </svg>
              </div>
              <div class="gauge-labels">
                <span>高风险</span>
                <span>中风险</span>
                <span>低风险</span>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Search and Filters -->
      <div class="search-section">
        <div class="search-bar">
          <input 
            type="text" 
            v-model="searchQuery"
            placeholder="搜索文档标题、关键词或内容..."
            class="search-input"
          />
          <button class="search-btn">🔍 搜索</button>
        </div>

        <div class="filters">
          <div class="filter-group">
            <label>文档类型</label>
            <select v-model="selectedType">
              <option value="">全部类型</option>
              <option v-for="type in documentTypes" :key="type" :value="type">
                {{ type }}
              </option>
            </select>
          </div>

          <div class="filter-group">
            <label>国家/地区</label>
            <select v-model="selectedCountry">
              <option value="">全部国家</option>
              <option v-for="country in countries" :key="country" :value="country">
                {{ country }}
              </option>
            </select>
          </div>

          <div class="filter-group">
            <label>语言</label>
            <select v-model="selectedLanguage">
              <option value="">全部语言</option>
              <option v-for="lang in languages" :key="lang" :value="lang">
                {{ lang }}
              </option>
            </select>
          </div>

          <div class="filter-group">
            <label>排序</label>
            <select v-model="sortBy">
              <option value="date">发布日期</option>
              <option value="title">标题</option>
            </select>
          </div>

          <button class="btn-clear" @click="clearFilters">清除筛选</button>
        </div>
      </div>

      <!-- Results Info -->
      <div class="results-info">
        <span>共找到 <strong>{{ filteredDocuments.length }}</strong> 篇文档</span>
      </div>

      <!-- Document List -->
      <div class="document-list">
        <div 
          v-for="doc in paginatedDocuments" 
          :key="doc.id" 
          class="document-card"
        >
          <div class="doc-header">
            <h3 class="doc-title">{{ doc.title }}</h3>
            <div class="doc-meta">
              <span class="meta-item">
                <span class="icon">📄</span>
                {{ doc.type }}
              </span>
              <span class="meta-item">
                <span class="icon">🌍</span>
                {{ doc.country }}
              </span>
              <span class="meta-item">
                <span class="icon">🌐</span>
                {{ doc.language }}
              </span>
            </div>
          </div>

          <p class="doc-summary">{{ doc.summary }}</p>

          <div class="doc-keywords">
            <span v-for="keyword in doc.keywords" :key="keyword" class="keyword-tag">
              {{ keyword }}
            </span>
          </div>

          <div class="doc-footer">
            <div class="doc-dates">
              <span>发布：{{ doc.publishDate }}</span>
              <span v-if="doc.effectiveDate">生效：{{ doc.effectiveDate }}</span>
            </div>
            <div class="doc-actions">
              <button class="btn-view" @click="viewDocument(doc)">查看详情</button>
              <button class="btn-download">下载文档</button>
            </div>
          </div>
        </div>
      </div>

      <!-- Pagination -->
      <div v-if="totalPages > 1" class="pagination">
        <button 
          class="page-btn" 
          :disabled="currentPage === 1"
          @click="goToPage(currentPage - 1)"
        >
          上一页
        </button>
        
        <button 
          v-for="page in totalPages" 
          :key="page"
          :class="['page-btn', { active: currentPage === page }]"
          @click="goToPage(page)"
        >
          {{ page }}
        </button>

        <button 
          class="page-btn" 
          :disabled="currentPage === totalPages"
          @click="goToPage(currentPage + 1)"
        >
          下一页
        </button>
      </div>

      <div v-if="filteredDocuments.length === 0" class="no-results">
        <span class="icon">🔍</span>
        <p>未找到匹配的文档</p>
        <button class="btn-clear" @click="clearFilters">清除筛选条件</button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.documents {
  background: #0d0d12;
  min-height: calc(100vh - 70px);
  padding: 40px 0;
}

.container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 20px;
}

/* Dashboard Styles */
.dashboard {
  margin-bottom: 40px;
}

.dashboard-header {
  text-align: center;
  margin-bottom: 30px;
}

.dashboard-header h2 {
  font-size: 28px;
  color: #ffd700;
  margin-bottom: 10px;
}

.dashboard-header p {
  color: #888;
  font-size: 14px;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
  margin-bottom: 30px;
}

.stat-card {
  background: linear-gradient(145deg, #1a1a2e 0%, #16213e 100%);
  border-radius: 12px;
  padding: 24px;
  border: 1px solid #2a2a4a;
}

.stat-value {
  font-size: 48px;
  font-weight: 700;
  color: #ffd700;
  margin-bottom: 8px;
}

.stat-label {
  color: #aaa;
  font-size: 14px;
  margin-bottom: 8px;
}

.stat-trend {
  color: #4ecdc4;
  font-size: 12px;
}

.charts-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(450px, 1fr));
  gap: 20px;
}

.chart-card {
  background: linear-gradient(145deg, #1a1a2e 0%, #16213e 100%);
  border-radius: 12px;
  padding: 20px;
  border: 1px solid #2a2a4a;
}

.chart-header {
  margin-bottom: 20px;
}

.chart-header h3 {
  color: #fff;
  font-size: 16px;
  margin: 0;
}

.chart-content {
  display: flex;
  align-items: center;
  gap: 20px;
}

.pie-chart svg {
  width: 150px;
  height: 150px;
}

.legend {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 12px;
  color: #aaa;
}

.legend-color {
  width: 12px;
  height: 12px;
  border-radius: 3px;
}

.legend-value {
  margin-left: auto;
  color: #ffd700;
}

.bar-chart-horizontal {
  width: 100%;
}

.bar-item {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 10px;
}

.bar-label {
  width: 90px;
  font-size: 12px;
  color: #aaa;
  white-space: nowrap;
}

.bar {
  flex: 1;
  height: 12px;
  background: linear-gradient(90deg, #ffd700 0%, #ff6b6b 100%);
  border-radius: 6px;
}

.bar-value {
  width: 40px;
  font-size: 12px;
  color: #ffd700;
  text-align: right;
}

.radar-chart svg {
  width: 150px;
  height: 150px;
}

.radar-labels {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 8px;
  font-size: 11px;
  color: #aaa;
}

.gauge-chart svg {
  width: 100%;
  height: 120px;
}

.gauge-labels {
  display: flex;
  justify-content: space-between;
  margin-top: 10px;
  font-size: 12px;
  color: #666;
}

.page-header {
  text-align: center;
  margin-bottom: 40px;
}

.page-header h1 {
  font-size: 36px;
  color: #fff;
  margin-bottom: 10px;
}

.page-header p {
  color: #888;
  font-size: 16px;
}

.search-section {
  background: linear-gradient(145deg, #1a1a2e 0%, #16213e 100%);
  padding: 30px;
  border-radius: 12px;
  border: 1px solid #2a2a4a;
  margin-bottom: 30px;
}

.search-bar {
  display: flex;
  gap: 12px;
  margin-bottom: 20px;
}

.search-input {
  flex: 1;
  padding: 14px 20px;
  border: 2px solid #2a2a4a;
  border-radius: 8px;
  font-size: 16px;
  transition: all 0.3s ease;
  background: #0d0d12;
  color: #fff;
}

.search-input:focus {
  outline: none;
  border-color: #ffd700;
  box-shadow: 0 0 0 3px rgba(255, 215, 0, 0.1);
}

.search-btn {
  padding: 14px 32px;
  background: linear-gradient(135deg, #ffd700 0%, #ffaa00 100%);
  color: #1a1a2e;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-weight: 600;
}

.search-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 20px rgba(255, 215, 0, 0.3);
}

.filters {
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
  align-items: flex-end;
}

.filter-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.filter-group label {
  font-size: 13px;
  color: #aaa;
  font-weight: 500;
}

.filter-group select {
  padding: 10px 16px;
  border: 1px solid #2a2a4a;
  border-radius: 6px;
  font-size: 14px;
  min-width: 150px;
  cursor: pointer;
  background: #0d0d12;
  color: #fff;
}

.filter-group select:focus {
  outline: none;
  border-color: #ffd700;
}

.btn-clear {
  padding: 10px 20px;
  background: #2a2a4a;
  color: #aaa;
  border: 1px solid #3a3a5a;
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.btn-clear:hover {
  background: #3a3a5a;
  color: #fff;
}

.results-info {
  margin-bottom: 20px;
  color: #aaa;
  font-size: 14px;
}

.document-list {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.document-card {
  background: linear-gradient(145deg, #1a1a2e 0%, #16213e 100%);
  border-radius: 12px;
  padding: 24px;
  border: 1px solid #2a2a4a;
  transition: all 0.3s ease;
}

.document-card:hover {
  transform: translateY(-4px);
  border-color: #ffd700;
}

.doc-header {
  margin-bottom: 16px;
}

.doc-title {
  font-size: 20px;
  color: #fff;
  margin-bottom: 12px;
}

.doc-meta {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
}

.meta-item {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 14px;
  color: #aaa;
}

.icon {
  font-size: 16px;
}

.doc-summary {
  color: #888;
  line-height: 1.6;
  margin-bottom: 16px;
}

.doc-keywords {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
  margin-bottom: 16px;
}

.keyword-tag {
  padding: 4px 12px;
  background: #2a2a4a;
  color: #ffd700;
  border-radius: 4px;
  font-size: 13px;
}

.doc-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 16px;
  border-top: 1px solid #2a2a4a;
}

.doc-dates {
  display: flex;
  gap: 20px;
  font-size: 13px;
  color: #666;
}

.doc-actions {
  display: flex;
  gap: 10px;
}

.btn-view,
.btn-download {
  padding: 8px 20px;
  border-radius: 6px;
  font-size: 14px;
  cursor: pointer;
  transition: all 0.3s ease;
  border: none;
}

.btn-view {
  background: linear-gradient(135deg, #ffd700 0%, #ffaa00 100%);
  color: #1a1a2e;
  font-weight: 600;
}

.btn-view:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(255, 215, 0, 0.3);
}

.btn-download {
  background: transparent;
  color: #ffd700;
  border: 1px solid #ffd700;
}

.btn-download:hover {
  background: #ffd700;
  color: #1a1a2e;
}

.pagination {
  display: flex;
  justify-content: center;
  gap: 8px;
  margin-top: 40px;
}

.page-btn {
  padding: 10px 16px;
  border: 1px solid #2a2a4a;
  background: #1a1a2e;
  color: #aaa;
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.page-btn:hover:not(:disabled) {
  border-color: #ffd700;
  color: #ffd700;
}

.page-btn.active {
  background: linear-gradient(135deg, #ffd700 0%, #ffaa00 100%);
  color: #1a1a2e;
  border-color: #ffd700;
  font-weight: 600;
}

.page-btn:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

.no-results {
  text-align: center;
  padding: 60px 20px;
  background: linear-gradient(145deg, #1a1a2e 0%, #16213e 100%);
  border-radius: 12px;
  border: 1px solid #2a2a4a;
}

.no-results .icon {
  font-size: 48px;
  display: block;
  margin-bottom: 16px;
  color: #444;
}

.no-results p {
  color: #888;
  font-size: 16px;
  margin-bottom: 20px;
}

@media (max-width: 768px) {
  .search-bar {
    flex-direction: column;
  }
  
  .filters {
    flex-direction: column;
  }
  
  .filter-group select {
    width: 100%;
  }
  
  .doc-footer {
    flex-direction: column;
    gap: 16px;
  }
  
  .doc-actions {
    width: 100%;
    justify-content: center;
  }
}
</style>
