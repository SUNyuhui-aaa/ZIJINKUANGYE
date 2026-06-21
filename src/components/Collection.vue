<script setup>
import { ref } from 'vue'

const formData = ref({
  documentTitle: '',
  documentType: '',
  country: '',
  language: '',
  publishDate: '',
  effectiveDate: '',
  source: '',
  keywords: '',
  description: '',
  file: null
})

const documentTypes = ref([
  '法律法规',
  '政策文件',
  '行业标准',
  '合规指南',
  '监管通知',
  '其他'
])

const countries = ref([
  '中国',
  '澳大利亚',
  '加拿大',
  '秘鲁',
  '刚果(金)',
  '哥伦比亚',
  '俄罗斯',
  '塞尔维亚',
  '其他'
])

const languages = ref([
  '中文',
  '英文',
  '西班牙语',
  '法语',
  '俄语',
  '其他'
])

const isSubmitting = ref(false)
const submitSuccess = ref(false)

const collectionInfo = ref({
  title: '智能文本采集系统',
  description: '我们的智能文本采集系统采用先进的自然语言处理技术和机器学习算法，帮助您高效地采集、整理和管理跨境合规文档。系统支持多种文档格式的自动识别和智能解析，确保信息的准确性和完整性。',
  features: [
    {
      icon: '🤖',
      title: '智能识别',
      description: '自动识别PDF、Word、Excel等多种文档格式，智能提取关键信息'
    },
    {
      icon: '🌐',
      title: '多语言支持',
      description: '支持中文、英文、西班牙语、法语、俄语等40余种语言的文档处理'
    },
    {
      icon: '⚡',
      title: '快速处理',
      description: '批量文档快速采集，大幅提升工作效率，节省人工成本'
    },
    {
      icon: '🔒',
      title: '安全保障',
      description: '采用加密传输和存储技术，确保文档信息的安全性和保密性'
    }
  ],
  steps: [
    { step: 1, title: '填写文档信息', description: '完整填写文档的基本信息，包括标题、类型、适用国家等' },
    { step: 2, title: '上传文档文件', description: '支持PDF、Word、Excel等多种格式，单个文件不超过50MB' },
    { step: 3, title: '系统智能解析', description: '系统自动解析文档内容，提取关键信息和摘要' },
    { step: 4, title: '审核与发布', description: '专业团队审核文档内容，确保信息准确无误后发布' }
  ],
  tips: [
    '请确保上传的文档已获得合法授权，不侵犯第三方权益',
    '文档标题应准确反映文档内容，便于后续检索和管理',
    '关键词标签有助于文档的分类和检索，建议填写3-5个相关关键词',
    '文档摘要应简明扼要地概括文档的主要内容，字数建议在50-200字之间',
    '文档将在24小时内完成审核，审核通过后即可在平台展示'
  ]
})

const handleFileUpload = (event) => {
  const file = event.target.files[0]
  if (file) {
    formData.value.file = file
  }
}

const submitForm = async () => {
  isSubmitting.value = true
  
  // 模拟提交过程
  await new Promise(resolve => setTimeout(resolve, 1500))
  
  isSubmitting.value = false
  submitSuccess.value = true
  
  // 重置表单
  setTimeout(() => {
    formData.value = {
      documentTitle: '',
      documentType: '',
      country: '',
      language: '',
      publishDate: '',
      effectiveDate: '',
      source: '',
      keywords: '',
      description: '',
      file: null
    }
    submitSuccess.value = false
  }, 3000)
}
</script>

<template>
  <div class="collection">
    <div class="container">
      <div class="page-header">
        <h1>文本采集</h1>
        <p>上传和录入跨境合规文档信息</p>
      </div>

      <div class="collection-content">
        <!-- Introduction Section -->
        <div class="intro-section">
          <div class="intro-header">
            <h2 class="intro-title">{{ collectionInfo.title }}</h2>
            <p class="intro-description">{{ collectionInfo.description }}</p>
          </div>
          
          <div class="features-grid">
            <div v-for="feature in collectionInfo.features" :key="feature.title" class="feature-card">
              <div class="feature-icon">{{ feature.icon }}</div>
              <h3 class="feature-title">{{ feature.title }}</h3>
              <p class="feature-description">{{ feature.description }}</p>
            </div>
          </div>

          <div class="steps-section">
            <h3 class="steps-title">📋 采集流程</h3>
            <div class="steps-grid">
              <div v-for="step in collectionInfo.steps" :key="step.step" class="step-card">
                <div class="step-number">{{ step.step }}</div>
                <div class="step-content">
                  <h4 class="step-title">{{ step.title }}</h4>
                  <p class="step-description">{{ step.description }}</p>
                </div>
              </div>
            </div>
          </div>

          <div class="tips-section">
            <h3 class="tips-title">💡 温馨提示</h3>
            <ul class="tips-list">
              <li v-for="(tip, index) in collectionInfo.tips" :key="index">
                {{ tip }}
              </li>
            </ul>
          </div>
        </div>

        <div class="form-section">
          <div class="form-card">
            <h2 class="form-title">
              <span class="icon">📝</span>
              文档信息录入
            </h2>

            <form @submit.prevent="submitForm" class="collection-form">
              <div class="form-row">
                <div class="form-group">
                  <label for="documentTitle">文档标题 *</label>
                  <input 
                    type="text" 
                    id="documentTitle" 
                    v-model="formData.documentTitle"
                    placeholder="请输入文档标题"
                    required
                  />
                </div>
              </div>

              <div class="form-row two-columns">
                <div class="form-group">
                  <label for="documentType">文档类型 *</label>
                  <select id="documentType" v-model="formData.documentType" required>
                    <option value="">请选择文档类型</option>
                    <option v-for="type in documentTypes" :key="type" :value="type">
                      {{ type }}
                    </option>
                  </select>
                </div>

                <div class="form-group">
                  <label for="country">适用国家/地区 *</label>
                  <select id="country" v-model="formData.country" required>
                    <option value="">请选择国家/地区</option>
                    <option v-for="country in countries" :key="country" :value="country">
                      {{ country }}
                    </option>
                  </select>
                </div>
              </div>

              <div class="form-row two-columns">
                <div class="form-group">
                  <label for="language">文档语言 *</label>
                  <select id="language" v-model="formData.language" required>
                    <option value="">请选择语言</option>
                    <option v-for="lang in languages" :key="lang" :value="lang">
                      {{ lang }}
                    </option>
                  </select>
                </div>

                <div class="form-group">
                  <label for="source">文档来源</label>
                  <input 
                    type="text" 
                    id="source" 
                    v-model="formData.source"
                    placeholder="如：政府官网、监管机构等"
                  />
                </div>
              </div>

              <div class="form-row two-columns">
                <div class="form-group">
                  <label for="publishDate">发布日期 *</label>
                  <input 
                    type="date" 
                    id="publishDate" 
                    v-model="formData.publishDate"
                    required
                  />
                </div>

                <div class="form-group">
                  <label for="effectiveDate">生效日期</label>
                  <input 
                    type="date" 
                    id="effectiveDate" 
                    v-model="formData.effectiveDate"
                  />
                </div>
              </div>

              <div class="form-row">
                <div class="form-group">
                  <label for="keywords">关键词</label>
                  <input 
                    type="text" 
                    id="keywords" 
                    v-model="formData.keywords"
                    placeholder="多个关键词用逗号分隔"
                  />
                </div>
              </div>

              <div class="form-row">
                <div class="form-group">
                  <label for="description">文档摘要</label>
                  <textarea 
                    id="description" 
                    v-model="formData.description"
                    placeholder="请输入文档摘要或主要内容描述"
                    rows="4"
                  ></textarea>
                </div>
              </div>

              <div class="form-row">
                <div class="form-group">
                  <label for="file">上传文档</label>
                  <div class="file-upload">
                    <input 
                      type="file" 
                      id="file" 
                      @change="handleFileUpload"
                      accept=".pdf,.doc,.docx,.txt"
                    />
                    <div class="file-upload-label">
                      <span class="icon">📎</span>
                      <span v-if="formData.file">{{ formData.file.name }}</span>
                      <span v-else>点击或拖拽文件到此处上传</span>
                    </div>
                  </div>
                  <small class="file-hint">支持格式：PDF、DOC、DOCX、TXT，最大10MB</small>
                </div>
              </div>

              <div class="form-actions">
                <button type="submit" class="btn btn-primary" :disabled="isSubmitting">
                  <span v-if="isSubmitting">提交中...</span>
                  <span v-else>提交文档</span>
                </button>
                <button type="reset" class="btn btn-secondary">重置</button>
              </div>

              <div v-if="submitSuccess" class="success-message">
                <span class="icon">✅</span>
                文档提交成功！感谢您的贡献。
              </div>
            </form>
          </div>
        </div>

        <div class="info-section">
          <div class="info-card">
            <h3>
              <span class="icon">💡</span>
              采集说明
            </h3>
            <ul>
              <li>请确保上传的文档内容真实、准确</li>
              <li>标有 * 的字段为必填项</li>
              <li>关键词有助于文档检索和分类</li>
              <li>文档摘要应简明扼要地概括主要内容</li>
              <li>上传的文档将经过审核后发布</li>
            </ul>
          </div>

          <div class="info-card">
            <h3>
              <span class="icon">📊</span>
              采集统计
            </h3>
            <div class="stats-mini">
              <div class="stat-item">
                <span class="stat-value">1,245</span>
                <span class="stat-label">本月采集</span>
              </div>
              <div class="stat-item">
                <span class="stat-value">89%</span>
                <span class="stat-label">审核通过率</span>
              </div>
              <div class="stat-item">
                <span class="stat-value">24h</span>
                <span class="stat-label">平均处理时间</span>
              </div>
            </div>
          </div>

          <div class="info-card">
            <h3>
              <span class="icon">❓</span>
              常见问题
            </h3>
            <div class="faq-item">
              <strong>Q: 文档审核需要多长时间？</strong>
              <p>A: 一般在24小时内完成审核。</p>
            </div>
            <div class="faq-item">
              <strong>Q: 支持哪些文档格式？</strong>
              <p>A: 支持PDF、DOC、DOCX、TXT格式。</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.collection {
  background: #f8fafc;
  min-height: calc(100vh - 70px);
  padding: 40px 0;
}

.container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 20px;
}

.page-header {
  text-align: center;
  margin-bottom: 40px;
}

.page-header h1 {
  font-size: 36px;
  color: #1e3c72;
  margin-bottom: 10px;
}

.page-header p {
  color: #666;
  font-size: 18px;
}

.collection-content {
  display: grid;
  grid-template-columns: 1fr 350px;
  gap: 30px;
}

/* Introduction Section */
.intro-section {
  grid-column: 1 / -1;
  background: white;
  border-radius: 12px;
  padding: 40px;
  margin-bottom: 30px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
}

.intro-header {
  text-align: center;
  margin-bottom: 40px;
}

.intro-title {
  font-size: 28px;
  color: #1e3c72;
  margin-bottom: 15px;
  font-weight: 600;
}

.intro-description {
  font-size: 16px;
  color: #666;
  line-height: 1.8;
  max-width: 900px;
  margin: 0 auto;
}

.features-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 25px;
  margin-bottom: 40px;
}

.feature-card {
  background: linear-gradient(135deg, #f8f9ff 0%, #e8ecf1 100%);
  padding: 30px;
  border-radius: 12px;
  text-align: center;
  transition: all 0.3s ease;
  border: 2px solid transparent;
}

.feature-card:hover {
  transform: translateY(-5px);
  border-color: #667eea;
  box-shadow: 0 8px 25px rgba(102, 126, 234, 0.15);
}

.feature-icon {
  font-size: 48px;
  margin-bottom: 15px;
}

.feature-title {
  font-size: 20px;
  color: #1e3c72;
  margin-bottom: 10px;
  font-weight: 600;
}

.feature-description {
  font-size: 14px;
  color: #666;
  line-height: 1.6;
}

.steps-section {
  margin-bottom: 40px;
}

.steps-title {
  font-size: 24px;
  color: #1e3c72;
  margin-bottom: 25px;
  font-weight: 600;
}

.steps-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 20px;
}

.step-card {
  display: flex;
  gap: 20px;
  background: #f8f9ff;
  padding: 25px;
  border-radius: 12px;
  transition: all 0.3s ease;
}

.step-card:hover {
  background: #e8ecf1;
  transform: translateX(5px);
}

.step-number {
  width: 50px;
  height: 50px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
  font-weight: 700;
  flex-shrink: 0;
}

.step-content {
  flex: 1;
}

.step-title {
  font-size: 18px;
  color: #1e3c72;
  margin-bottom: 8px;
  font-weight: 600;
}

.step-description {
  font-size: 14px;
  color: #666;
  line-height: 1.6;
}

.tips-section {
  background: #fff9e6;
  padding: 30px;
  border-radius: 12px;
  border-left: 4px solid #ffc107;
}

.tips-title {
  font-size: 20px;
  color: #1e3c72;
  margin-bottom: 20px;
  font-weight: 600;
}

.tips-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.tips-list li {
  padding: 10px 0;
  color: #666;
  font-size: 14px;
  line-height: 1.8;
  position: relative;
  padding-left: 25px;
}

.tips-list li:before {
  content: '✓';
  position: absolute;
  left: 0;
  color: #ffc107;
  font-weight: bold;
  font-size: 16px;
}

.form-section {
  background: white;
  border-radius: 12px;
  padding: 40px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
}

.form-title {
  font-size: 24px;
  color: #1e3c72;
  margin-bottom: 30px;
  display: flex;
  align-items: center;
  gap: 10px;
}

.icon {
  font-size: 24px;
}

.collection-form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.form-row {
  display: flex;
  gap: 20px;
}

.form-row.two-columns {
  display: grid;
  grid-template-columns: 1fr 1fr;
}

.form-group {
  flex: 1;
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
.form-group select,
.form-group textarea {
  padding: 12px 16px;
  border: 1px solid #ddd;
  border-radius: 8px;
  font-size: 14px;
  transition: all 0.3s ease;
}

.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.file-upload {
  position: relative;
}

.file-upload input[type="file"] {
  position: absolute;
  opacity: 0;
  width: 100%;
  height: 100%;
  cursor: pointer;
}

.file-upload-label {
  padding: 40px;
  border: 2px dashed #ddd;
  border-radius: 8px;
  text-align: center;
  color: #666;
  transition: all 0.3s ease;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
}

.file-upload:hover .file-upload-label {
  border-color: #667eea;
  color: #667eea;
}

.file-hint {
  color: #999;
  font-size: 12px;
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

.info-section {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.info-card {
  background: white;
  border-radius: 12px;
  padding: 24px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
}

.info-card h3 {
  font-size: 18px;
  color: #1e3c72;
  margin-bottom: 16px;
  display: flex;
  align-items: center;
  gap: 8px;
}

.info-card ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.info-card li {
  padding: 8px 0;
  color: #666;
  font-size: 14px;
  border-bottom: 1px solid #f0f0f0;
}

.info-card li:last-child {
  border-bottom: none;
}

.stats-mini {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 15px;
}

.stat-item {
  text-align: center;
}

.stat-value {
  display: block;
  font-size: 24px;
  font-weight: 700;
  color: #667eea;
  margin-bottom: 4px;
}

.stat-label {
  font-size: 12px;
  color: #999;
}

.faq-item {
  margin-bottom: 16px;
}

.faq-item strong {
  display: block;
  color: #333;
  margin-bottom: 4px;
  font-size: 14px;
}

.faq-item p {
  color: #666;
  font-size: 13px;
  margin: 0;
}

@media (max-width: 1024px) {
  .collection-content {
    grid-template-columns: 1fr;
  }
  
  .info-section {
    order: -1;
  }
}

@media (max-width: 768px) {
  .form-row.two-columns {
    grid-template-columns: 1fr;
  }
  
  .form-card {
    padding: 24px;
  }
  
  .stats-mini {
    grid-template-columns: 1fr;
  }
}
</style>
