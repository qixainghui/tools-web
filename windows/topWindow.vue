<template>
  <view class="top-main">
    <!-- 左侧：图标 + 标题（保留原结构，已缩小） -->
    <view class="sidebar-header">
      <view class="sidebar-header-content">
        <!-- 霓虹图标 -->
        <view class="neon-icon-wrapper">
          <uni-icons type="fire" size="20" class="neon-icon"></uni-icons>
        </view>
        <!-- 主标题 -->
        <text class="sidebar-title">SUPER.TOOLS</text>
        <!-- 故障效果（装饰，不占布局） -->
        <view class="glitch-effect">
          <text class="glitch-text">SUPER.TOOLS</text>
        </view>
		<!-- 故障效果（装饰，不占布局） -->
		<!-- <view class="glitch-effect" style="margin-top: 24px;">
		  <text class="glitch-text">SUPER.TOOLS</text>
		</view> -->
      </view>
    </view>

    <!-- 中间：滚动消息 -->
    <view class="marquee-container">
      <scroll-marquee
        :messages="messages"
        :duration="600000"
        :paused="isPaused"
        :height="30"
        :font-size="14"
        :glow="enableGlow"
        @click=""
      />
    </view>

    <!-- 右侧：时间 -->
    <view class="time-container">
      <text class="date-text">{{ currentDate }} 星期{{ week }}</text>
      <text class="time-text">{{ currentTime }}</text>
    </view>
  </view>
</template>

<script>
import { notice_message } from '../common/common.js'

export default {
  data() {
    return {
      currentTime: '',
      currentDate: '',
      week: '',
      isPaused: false,
      enableGlow: true,
      messages: notice_message,
    }
  },
  mounted() {
    this.updateTime()
    this.timer = setInterval(() => {
      this.updateTime()
    }, 1000)
  },
  beforeDestroy() {
    if (this.timer) clearInterval(this.timer)
  },
  methods: {
    updateTime() {
      const now = new Date()
      const year = now.getFullYear()
      const month = String(now.getMonth() + 1).padStart(2, '0')
      const day = String(now.getDate()).padStart(2, '0')
      const hours = String(now.getHours()).padStart(2, '0')
      const minutes = String(now.getMinutes()).padStart(2, '0')
      const seconds = String(now.getSeconds()).padStart(2, '0')
      const weeks = ['日', '一', '二', '三', '四', '五', '六']
      const week = weeks[now.getDay()]

      this.currentDate = `${year}年${month}月${day}日`
      this.currentTime = `${hours}:${minutes}:${seconds}`
      this.week = week
    }
  }
}
</script>

<style>
/* 主容器：横向排列，固定高度 80px */
.top-main {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 1000; /* 高于侧边栏 */
  display: flex;
  height: 80px;
  background-color: #121212;
  border-bottom: 1px solid #2a2a2a;
  box-shadow: 
    0 1px 4px rgba(0, 0, 0, 0.2),
    0 0 8px rgba(0, 255, 255, 0.1);
  overflow: hidden;
  font-family: 'Segoe UI', sans-serif;
  align-items: center; /* 垂直居中 */
  padding: 0 10px;
}

/* 左侧标题区域 */
.sidebar-header {
  width: 120px;
  display: flex;
  justify-content: center;
  align-items: start;
  padding: 0px 10px 0px 8px;
  position: relative;
  margin-bottom: 20px;
}

.sidebar-header-content {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
}

/* 图标优化 */
.neon-icon-wrapper {
  margin-top: 8px;
}

.neon-icon {
  color: #00ffff !important;
  font-size: 28px !important;
  
  text-shadow: 
    0 0 3px #00ffff, 
    0 0 6px #00ffff, 
    0 0 12px #00ffff;
  animation: neon-glow-pulse 2s infinite alternate;
}

/* 标题文字 */
.sidebar-title {
  font-size: 16px;
  font-weight: bold;
  color: #ffffff;
  text-shadow: 
    0 0 2px #ffffff, 
    0 0 4px #00ffff, 
    0 0 8px #00ffff;
  letter-spacing: 0.3px;
  white-space: nowrap;
  margin-top: 4px;
}

/* 故障效果 */
.glitch-effect {
  position: absolute;
  top: 28px;
  left: 50%;
  transform: translateX(-50%);
  width: 100%;
  height: 24px;
  overflow: hidden;
  pointer-events: none;
}

.glitch-text {
  position: relative;
  font-size: 16px;
  font-weight: bold;
  color: transparent;
  background-clip: text;
  -webkit-background-clip: text;
  background-image: linear-gradient(90deg, #ff00ff, #00ffff, #ffff00);
  animation: glitch-anim 3s infinite linear alternate-reverse;
  opacity: 0.12;
  white-space: nowrap;
}

/* 滚动消息区域 */
.marquee-container {
  flex: 1;
  height: 30px;
  margin: 0 12px;
  display: flex;
  align-items: center;
  overflow: hidden;
}

/* 时间区域 */
.time-container {
  width: 160px;
  padding: 0 12px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  text-align: right;
  color: #dadcfd;
  font-family: 'Courier New', monospace;
}

.date-text {
  font-size: 12px;
  opacity: 0.75;
  letter-spacing: 0.2px;
}

.time-text {
  font-size: 15px;
  font-weight: 600;
  opacity: 0.95;
  letter-spacing: 0.6px;
  text-shadow: 0 0 2px #00ffff;
}
</style>

<!-- 动画定义 -->
<style>
@keyframes neon-glow-pulse {
  0% {
    text-shadow: 0 0 3px #00ffff, 0 0 6px #00ffff, 0 0 12px #00ffff;
  }
  100% {
    text-shadow: 0 0 5px #00ffff, 0 0 10px #00ffff, 0 0 20px #00ffff;
  }
}

@keyframes glitch-anim {
  0% { transform: translate(0); }
  2% { transform: translate(-1px, 1px); }
  4% { transform: translate(-1px, -1px); }
  6% { transform: translate(1px, 1px); }
  8% { transform: translate(1px, -1px); }
  10% { transform: translate(2px, 2px); }
  12% { transform: translate(0); }
  100% { transform: translate(0); }
}
</style>