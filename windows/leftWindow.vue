<template>
  <view class="left-main">
    <!-- 侧边栏 -->
    <view class="cyberpunk-sidebar">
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
  </view>
</template>

<script>
export default {
  data() {
    return {
      selectedIndex: 0,
      navItems: [
        { title: 'JSON解析',  component: '/pages/json-tools/json-tools' },
        { title: '加解密编码',  component: '/pages/code-tools/code-tools' },
		{ title: '生成工具',  component: '/pages/gen-tools/gen-tools' },
		// { title: '加解密编码',  component: '/pages/code-tools/code-tools' },
		// { title: '加解密编码',  component: '/pages/code-tools/code-tools' },
		// { title: '加解密编码',  component: '/pages/code-tools/code-tools' },
		// { title: '加解密编码',  component: '/pages/code-tools/code-tools' },
		// { title: '加解密编码',  component: '/pages/code-tools/code-tools' },
		// { title: '加解密编码',  component: '/pages/code-tools/code-tools' },
		// { title: '加解密编码',  component: '/pages/code-tools/code-tools' },
		// { title: '加解密编码',  component: '/pages/code-tools/code-tools' },
		// { title: '加解密编码',  component: '/pages/code-tools/code-tools' },
		// { title: '加解密编码',  component: '/pages/code-tools/code-tools' },
		// { title: '加解密编码',  component: '/pages/code-tools/code-tools' },
		// { title: '加解密编码',  component: '/pages/code-tools/code-tools' },
		// { title: '加解密编码',  component: '/pages/code-tools/code-tools' },
		// { title: '加解密编码',  component: '/pages/code-tools/code-tools' },
		// { title: '加解密编码',  component: '/pages/code-tools/code-tools' },
		// { title: '加解密编码',  component: '/pages/code-tools/code-tools' },
		// { title: '加解密编码',  component: '/pages/code-tools/code-tools' },
		// { title: '加解密编码',  component: '/pages/code-tools/code-tools' },
		// { title: '加解密编码',  component: '/pages/code-tools/code-tools' },
        // 可继续添加
      ]
    }
  },
  methods: {
    selectNavItem(index) {
      this.selectedIndex = index
      uni.redirectTo({
        url: this.navItems[this.selectedIndex].component,
      })
    }
  }
}
</script>
<style>
	.left-main {
	  display: flex;
	  flex-direction: row;
	  height: calc(100vh - 80px); /* ✅ 关键：减去顶部栏高度 */
	  background-color: #121212;
	  box-sizing: border-box;
	  position: fixed; /* ✅ 固定定位 */
	  top: 80px;       /* ✅ 紧贴顶部栏下方 */
	  left: 0;
	  width: 160px;     /* 与 sidebar 宽度一致 */
	  z-index: 990;     /* 低于顶部栏（如 z-index: 1000） */
	}
	
	/* --- 赛博朋克侧边栏 --- */
	.cyberpunk-sidebar {
	  width: 100%;
	  background: linear-gradient(135deg, #0a0a0a, #1a1a1a);
	  border-right: 1px solid #2a2a2a;
	  display: flex;
	  flex-direction: column;
	  box-shadow: 3px 0 15px rgba(0, 255, 255, 0.1);
	  height: 100%;     /* 占满 left-main 的高度 */
	  overflow: hidden; /* 防止内部滚动溢出 */
	}
	
	/* --- 导航区域：可滚动 --- */
	.sidebar-nav {
	  flex: 1;
	  overflow-y: auto; /* 允许滚动 */
	  padding: 15px;
	  scrollbar-width: thin;
	  scrollbar-color: #5e50b7 #1a1a1a;
	}
	
	/* 滚动条样式 */
	.sidebar-nav::-webkit-scrollbar {
	  width: 6px;
	}
	
	.sidebar-nav::-webkit-scrollbar-track {
	  background: #1a1a1a;
	  border-radius: 3px;
	}
	
	.sidebar-nav::-webkit-scrollbar-thumb {
	  background-color: #307cad;
	  border-radius: 3px;
	  border: 1px solid #5b9cff;
	}
	
	.sidebar-nav::-webkit-scrollbar-thumb:hover {
	  background-color: #269bff;
	}
	
	/* --- 按钮样式（保持不变） --- */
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
	  background: linear-gradient(145deg, #151515, #1c1c1c);
	  color: #d4d5db;
	  cursor: pointer;
	  transition: all 0.3s ease;
	  box-shadow: 
	    0 0 3px rgba(49, 142, 224, 0.7), 
	    0 0 4px rgba(37, 107, 193, 0.4),
	    inset 0 0 3px rgba(30, 106, 144, 0.3);
	  position: relative;
	  overflow: hidden;
	  font-family: 'Courier New', monospace;
	  letter-spacing: 0.5px;
	}
	
	.cyberpunk-btn .nav-icon {
	  margin-right: 10px;
	  color: #d6d3d8;
	  transition: all 0.3s ease;
	  text-shadow: none;
	}
	
	.cyberpunk-btn:hover {
	  background: linear-gradient(145deg, #1c1c1c, #252525);
	  color: #0091ff;
	  transform: translateY(-2px);
	}
	
	.cyberpunk-btn:hover .nav-icon {
	  color: #1eacff;
	  text-shadow: 0 0 5px #15b7ff;
	}
	
	.cyberpunk-btn.active {
	  background: linear-gradient(135deg, #0a0a2a, #1a1a3a);
	  color: #b1fdea;
	  box-shadow: 
	    0 0 10px rgba(35, 171, 255, 0.7), 
	    0 0 20px rgba(47, 173, 255, 0.4),
	    inset 0 0 10px rgba(54, 177, 255, 0.3);
	  border: 1px solid #1eacff;
	  z-index: 10;
	}
	
	.cyberpunk-btn.active .nav-icon {
	  color: #b1fdea;
	  text-shadow: 0 0 5px #b1fdea, 0 0 10px #b1fdea;
	}
	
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
	
	/* --- 动画 --- */
	@keyframes neon-border-animation {
	  0% { background-position: 0 0; }
	  100% { background-position: 400% 0; }
	}
	
	@keyframes glitch-anim {
	  0% { background-position: 0% 50%; }
	  50% { background-position: 100% 50%; }
	  100% { background-position: 0% 50%; }
	}
</style>