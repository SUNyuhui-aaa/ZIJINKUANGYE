<script setup>
defineProps({
  currentPage: String
})

const emit = defineEmits(['navigate'])

const menuItems = [
  { id: 'home', label: '首页', icon: '🏠' },
  { id: 'collection', label: '文本采集', icon: '📥' },
  { id: 'documents', label: '文档展示', icon: '📄' },
  { id: 'about', label: '关于我们', icon: 'ℹ️' },
  { id: 'contact', label: '联系我们', icon: '📞' }
]

const handleNavigate = (page) => {
  emit('navigate', page)
}
</script>

<template>
  <header class="header">
    <div class="header-container">
      <div class="logo" @click="handleNavigate('home')">
        <div class="logo-icon">⛏️</div>
        <div class="logo-text">
          <h1>紫金矿业</h1>
          <span>跨境合规文本采集与前端展示平台</span>
        </div>
      </div>
      
      <nav class="nav-menu">
        <a 
          v-for="item in menuItems" 
          :key="item.id"
          :class="['nav-item', { active: currentPage === item.id }]"
          @click="handleNavigate(item.id)"
        >
          <span class="nav-icon">{{ item.icon }}</span>
          <span class="nav-label">{{ item.label }}</span>
        </a>
      </nav>
    </div>
  </header>
</template>

<style scoped>
.header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  z-index: 1000;
}

.header-container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  height: 70px;
}

.logo {
  display: flex;
  align-items: center;
  gap: 12px;
  cursor: pointer;
  transition: transform 0.3s ease;
}

.logo:hover {
  transform: scale(1.02);
}

.logo-icon {
  font-size: 32px;
  background: rgba(255, 255, 255, 0.2);
  padding: 8px;
  border-radius: 8px;
}

.logo-text h1 {
  color: white;
  font-size: 20px;
  margin: 0;
  font-weight: 600;
}

.logo-text span {
  color: rgba(255, 255, 255, 0.8);
  font-size: 12px;
}

.nav-menu {
  display: flex;
  gap: 8px;
}

.nav-item {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 10px 16px;
  color: rgba(255, 255, 255, 0.8);
  text-decoration: none;
  border-radius: 6px;
  transition: all 0.3s ease;
  cursor: pointer;
  font-size: 14px;
}

.nav-item:hover {
  background: rgba(255, 255, 255, 0.15);
  color: white;
}

.nav-item.active {
  background: rgba(255, 255, 255, 0.25);
  color: white;
  font-weight: 500;
}

.nav-icon {
  font-size: 16px;
}

@media (max-width: 768px) {
  .header-container {
    flex-direction: column;
    height: auto;
    padding: 15px 20px;
  }
  
  .logo {
    margin-bottom: 15px;
  }
  
  .nav-menu {
    flex-wrap: wrap;
    justify-content: center;
  }
  
  .nav-label {
    display: none;
  }
  
  .nav-icon {
    font-size: 20px;
  }
}
</style>
