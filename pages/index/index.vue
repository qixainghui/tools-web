<template>
  <view class="container">
    <!-- 侧边栏 -->
    <view class="cyberpunk-sidebar">
        <view class="sidebar-header">
          <view class="sidebar-header-content">
            <!-- 优化后的霓虹图标，无倒影 -->
            <view class="neon-icon-wrapper">
              <uni-icons type="fire" size="32" class="neon-icon"></uni-icons>
            </view>
            <text class="sidebar-title cyberpunk-font">SUPER.TOOLS</text>
            <!-- 保留故障效果作为标题装饰 -->
           <view class="glitch-effect">
              <text class="glitch-text">SUPER.TOOLS</text>
            </view>
          </view>
        </view>
        <view class="sidebar-nav">
          <button
            v-for="(item, index) in navItems"
            :key="index"
            @click="selectNavItem(index)"
            :class="{ active: selectedIndex === index, 'cyberpunk-btn': true }"
          >
            <uni-icons v-if="item.icon" :type="item.icon" size="18" class="nav-icon"></uni-icons>
            <text>{{ item.title }}</text>
          </button>
        </view>
    </view>

    <!-- 主内容区域 -->
    <view class="main-content-wrapper">
      <!-- 信息面板 -->
      <view class="info-panel">
        <view class="marquee-container">
          <scroll-marquee
            :messages="messages"
            :duration="600000"
            :paused="isPaused"
            :height="40"
            :font-size="14"
            :glow="enableGlow"
            @click=""
          />
        </view>
        <view class="time-container">
          <text class="date-text">{{ currentDate }} 星期{{ week }}</text>
          <text class="time-text">{{ currentTime }}</text>
        </view>
      </view>

      <!-- 核心内容区：使用 calc() 计算高度以确保滚动 -->
      <!-- <view class="main-content-scroll-wrapper"> -->
        <!-- 关键：使用 scroll-view 并通过 calc() 设置明确高度 -->
          <!-- <view class="component-content-wrapper">
            <component :is="currentComponent"></component>
          </view> -->
      <!-- </view> -->

      <!-- 页脚 -->
      <!-- <view class="footer-placeholder"></view> -->
    </view>
  </view>
</template>

<script>
// 注意：请确保正确引入了 Content1, Content2, Content3, jsonToolsVue 组件
import Content1 from '../../components/Content1.vue';
import Content2 from '../../components/Content2.vue';
import Content3 from '../../components/Content3.vue';
import jsonToolsVue from '../../components/json-tools/json-tools.vue';
import codeToolsVue from '../../components/code-tools/code-tools.vue'
import {notice_message} from '../../common/common.js'

export default {
  data() {
    return {
      selectedIndex: 0,
      currentTime: '',
      currentDate: '',
      week: '',
	  
      isPaused: false,
      enableGlow: true,
	  messages : notice_message,
      navItems: [
        { title: 'JSON解析', component: 'jsonToolsVue' },
        { title: '加解密编码', component: 'codeToolsVue' },
        { title: '内容3', component: 'Content3' },
        { title: '内容1', component: 'Content1' },
        { title: '内容2', component: 'Content2' },
        { title: '内容3', component: 'Content3' },
        { title: '内容1', component: 'Content1' },
        { title: '内容2', component: 'Content2' },
        { title: '内容3', component: 'Content3' },
        { title: '内容1', component: 'Content1' },
		{ title: '内容3', component: 'Content3' },
		{ title: '内容1', component: 'Content1' },
		{ title: '内容2', component: 'Content2' },
		{ title: '内容3', component: 'Content3' },
		{ title: '内容1', component: 'Content1' }
      ]
    };
  },
  computed: {
    currentComponent() {
      return this.navItems[this.selectedIndex].component;
    }
  },
  mounted() {
    this.updateTime();
    this.timer = setInterval(() => {
      this.updateTime();
    }, 1000);
  },
  beforeDestroy() {
    if (this.timer) clearInterval(this.timer);
  },
  methods: {
    selectNavItem(index) {
      this.selectedIndex = index;
    },
    updateTime() {
      const now = new Date();
      const year = now.getFullYear();
      const month = String(now.getMonth() + 1).padStart(2, '0');
      const day = String(now.getDate()).padStart(2, '0');
      const hours = String(now.getHours()).padStart(2, '0');
      const minutes = String(now.getMinutes()).padStart(2, '0');
      const seconds = String(now.getSeconds()).padStart(2, '0');

      const weeks = ['日', '一', '二', '三', '四', '五', '六'];
      const week = weeks[now.getDay()];

      this.currentDate = `${year}年${month}月${day}日`;
      this.currentTime = `${hours}:${minutes}:${seconds}`;
      this.week = week;
    }
  },
  components: {
    jsonToolsVue,
	codeToolsVue,
    Content1,
    Content2,
    Content3
  }
};
</script>

<style scoped>
/* 容器：水平排列侧边栏和主内容 */
.container {
  display: flex;
  flex-direction: row;
  height: 100vh;
  background-color: #121212;
  /* overflow: hidden; 移除，让最外层控制 */
}

/* --- 侧边栏样式 --- */
/* --- 赛博朋克基础样式 --- */
.cyberpunk-font {
  font-family: 'Courier New', monospace;
  letter-spacing: 1px;
  font-weight: 600;
}

.cyberpunk-sidebar {
  width: 160px;
  background: linear-gradient(135deg, #0a0a0a, #1a1a1a);
  border-right: 1px solid #2a2a2a;
  display: flex;
  flex-direction: column;
  box-shadow: 3px 0 15px rgba(0, 255, 255, 0.1);
  height: 100vh;
}

.sidebar-header {
  padding: 20px 0;
  background-color: rgba(10, 10, 10, 0.7);
  margin-bottom: 10px;
  position: sticky;
  top: 0;
  z-index: 1000;
  flex-shrink: 0;
  text-align: center;
  border-bottom: 1px solid #333;
}

.sidebar-header-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  position: relative;
}

/* --- 优化后的霓虹图标 (无倒影) --- */
.neon-icon-wrapper {
  position: relative;
  margin-bottom: 10px;
}
.neon-icon {
  color: #00ffff !important;
  text-shadow: 0 0 5px #00ffff, 0 0 10px #00ffff; /* 发光效果 */
  animation: neon-glow-pulse 2s infinite alternate;
  transition: all 0.3s ease;
}

/* --- 标题样式 --- */
.sidebar-title {
  font-size: 20px;
  font-weight: bold;
  color: aliceblue;
  text-shadow: 0 0 5px aliceblue, 0 0 5px aliceblue, 0 0 15px #00ffff, 0 0 20px #00ffff;
  margin-bottom: 5px;
  position: relative;
  z-index: 2;
}

.glitch-effect {
  position: absolute;
  top: 60px;
  left: 50%;
  transform: translateX(-50%);
  overflow: hidden;
  height: 24px;
}
.glitch-text {
  position: relative;
  font-size: 20px;
  font-weight: bold;
  color: transparent;
  background-clip: text;
  -webkit-background-clip: text;
  background-image: linear-gradient(90deg, #ff00ff, #00ffff, #ffff00);
  animation: glitch-anim 5s infinite linear alternate-reverse;
  opacity: 0.1;
  white-space: nowrap;
}

/* --- 导航区域 --- */
.sidebar-nav {
  padding: 20px 15px 20px 15px;
  overflow-y: overlay;
  flex: 1;
  scrollbar-width: thin;
  scrollbar-color: #22b5ff #1a1a1a;
}
.sidebar-nav::-webkit-scrollbar {
  width: 8px;
}
.sidebar-nav::-webkit-scrollbar-track {
  background: #1a1a1a;
  border-radius: 4px;
}
.sidebar-nav::-webkit-scrollbar-thumb {
  background-color: #307cad;
  border-radius: 4px;
  border: 1px solid #5b9cff;
}
.sidebar-nav::-webkit-scrollbar-thumb:hover {
  background-color: #269bff;
}

/* --- 优化后的赛博朋克按钮样式 --- */
.cyberpunk-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 40px;
  font-size: 14px;
  padding: 0 15px;
  margin-bottom: 12px;
  border: none;
  border-radius: 6px;
  /* 未激活状态：更深、更暗的背景 */
  background: linear-gradient(145deg, #151515, #1c1c1c);
  color: #d4d5db; /* 暗淡的文字 */
  cursor: pointer;
  transition: all 0.3s ease;
  /* 内部阴影增加凹陷感 */
  box-shadow: 0 0 3px rgba(49, 142, 224, 0.7), 0 0 4px rgba(37, 107, 193, 0.4),
                  inset 0 0 3px rgba(30, 106, 144, 0.3);
  position: relative;
  overflow: hidden;
  font-family: 'Courier New', monospace;
  letter-spacing: 0.5px;
}
.cyberpunk-btn .nav-icon {
  margin-right: 10px;
  color: #d6d3d8; /* 暗淡的图标 */
  transition: all 0.3s ease; /* 图标颜色过渡 */
  text-shadow: none; /* 初始无发光 */
}
/* 悬停效果 - 从暗到亮 */
.cyberpunk-btn:hover {
  background: linear-gradient(145deg, #1c1c1c, #252525);
  color: #0091ff; /* 文字变亮 */
  /* box-shadow: 0 0 8px rgba(56, 168, 255, 0.3), inset 2px 2px 3px rgba(27, 27, 27, 0.3); */
  transform: translateY(-2px); /* 轻微上移 */
}
.cyberpunk-btn:hover .nav-icon {
   color: #1eacff; /* 图标变亮 */
   text-shadow: 0 0 5px #15b7ff; /* 图标发光 */
}

/* 激活状态 - 强烈的霓虹效果 */
.cyberpunk-btn.active {
  background: linear-gradient(135deg, #0a0a2a, #1a1a3a);
  color: #b1fdea;
  /* 强烈的外部发光和内部发光 */
  box-shadow: 0 0 10px rgba(35, 171, 255, 0.7), 0 0 20px rgba(47, 173, 255, 0.4),
              inset 0 0 10px rgba(54, 177, 255, 0.3);
  border: 1px solid #1eacff;
  transform: translateY(0); /* 重置悬停位移 */
  z-index: 10;
}
.cyberpunk-btn.active .nav-icon {
   color: #b1fdea;
   text-shadow: 0 0 5px #b1fdea, 0 0 10px #b1fdea;
}
/* 激活状态的动态霓虹边框 */
.cyberpunk-btn.active::before {
  content: '';
  position: absolute;
  top: -2px;
  left: -2px;
  right: -2px;
  bottom: -2px;
  background: linear-gradient(45deg, #ff00ff, #2f80ff, #00ff00, #ffff00, #ff00ff);
  background-size: 400%;
  border-radius: 8px;
  z-index: -1;
  animation: neon-border-animation 3s linear infinite;
  opacity: 0.7;
  filter: blur(5px);
}

/* --- 动画定义 --- */
@keyframes neon-glow-pulse {
  0% { text-shadow: 0 0 5px #00ffff; }
  100% { text-shadow: 0 0 10px #00ffff, 0 0 15px #00ffff; }
}

@keyframes glitch-anim {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

@keyframes neon-border-animation {
  0% { background-position: 0 0; }
  100% { background-position: 400% 0; }
}
/* --- 主内容区域样式 --- */
.main-content-wrapper {
  flex: 1;
  display: flex;
  flex-direction: column;
  /* height: 100vh; 不需要，flex 会自动填充 */
  background-color: #121212;
  border-radius: 10rpx;
  margin: 20rpx 20px 0px 20px;
  overflow: hidden; /* 隐藏溢出内容 */
}

/* 信息面板 */
.info-panel {
  display: flex;
  height: 80px; /* 固定高度 */
  background-color: #121212;
  border-radius: 12px;
  box-sizing: border-box;
  box-shadow: 0 0 8px rgba(0, 122, 255, 0.08);
  align-items: center;
  justify-content: space-between;
  flex-shrink: 0; /* 不收缩 */
  margin: 0 20rpx 20rpx 20rpx;
}

.marquee-container {
  flex: 1;
  max-width: 95%;
  height: 100%;
  display: flex;
  align-items: center;
}

.time-container {
  text-align: right;
  padding-right: 20rpx;
  flex: none;
  /* text-shadow: 0 0 2px #d2a8ff, 0 0 1px #dac9fd; */
  color: #dadcfd;
}

.date-text {
  font-size: 13px;
  opacity: 0.8;
  display: block;
}

.time-text {
  font-size: 18px;
  opacity: 0.95;
  font-weight: 500;
  letter-spacing: 0.5px;
  display: block;
  margin-top: 2px;
}

/* --- 核心修改部分 --- */
/* 移除了 calc 高度，准备通过 flex 获取高度 */
.main-content-scroll-wrapper {
  flex: 1; /* 关键：占据 .main-content-wrapper 的剩余空间 */
  background-color: #121212;
  border-radius: 10px;
  margin: 0 10px 0px 10px; /* 模拟 20rpx */
  /* 关键：自身可滚动，替代 scroll-view */
  overflow-y: auto;
  /* 可选：自定义滚动条样式 (如果平台支持) */
  scrollbar-width: thin;
  scrollbar-color: #4a4a8a #1a1a2e;
}

.main-content-scroll-wrapper::-webkit-scrollbar {
  width: 8px;
}

.main-content-scroll-wrapper::-webkit-scrollbar-track {
  background: #1a1a2e;
  border-radius: 4px;
}

.main-content-scroll-wrapper::-webkit-scrollbar-thumb {
  background-color: #4a4a8a;
  border-radius: 4px;
}

.component-content-wrapper {
  padding: 15px;
  box-sizing: border-box;
  /* 背景色区分内容区域 */
  background-color: #1e1e2d;
}

/* 页脚占位 */
.footer-placeholder {
  height: 40px;
  background-color: #e0e0e0;
  flex-shrink: 0;
  margin: 20rpx 10px 5px 10px; /* 与 info-panel 一致的外边距 */
}

/* --- 按钮样式 --- */

</style>




