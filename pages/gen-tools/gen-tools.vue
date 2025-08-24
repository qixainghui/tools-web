<template>
  <view class="cyberpunk-main">
    <view class="header">
      <text class="subtitle">代码工具集 - 生成UUID/GUID/密码等实用工具</text>
    </view>
    
    <view class="tool-container">
      <view style="padding: 0px 3px;">
		  <uni-segmented-control
		    :current="current" 
		    :values="items" 
		    @clickItem="onClickItem"
		    style-type="button"
		    active-color="#626293"
		  />
	  </view>
      
      <view class="content">
		  <view v-if="current === 0">
			<uuid-generator />
		  </view>
		  <view v-if="current === 1">
		  	<guid-generator />
		  </view>
		  <view v-if="current ===2 ">
			<PasswordGenerator />
		  </view>
		  <view v-if="current=== 3">
			<JiamiGenerator></JiamiGenerator>  
		  </view>
		  <view v-if= "current === 4">
			<PhotoGenerator></PhotoGenerator>  
		  </view>
      </view>
    </view>
  </view>
</template>

<script>
import 	UuidGenerator  from "../../components/uuid-generator/uuid-generator.vue"
import  GuidGenerator from "../../components/guid-generator/guid-generator.vue"
import  PasswordGenerator from "../../components/password-generator/password-generator.vue"
import  JiamiGenerator from "../../components/jiami-generator/jiami-generator.vue"
import  PhotoGenerator from "../../components/photo-generator/photo-generator.vue"
export default {
  components:{
	  UuidGenerator,
	  GuidGenerator,
	  PasswordGenerator,
	  JiamiGenerator,
	  PhotoGenerator
  },
  data() {
    return {
      items: ['UUID生成', 'GUID生成', '密码生成', '对称加密/解密', '图片转码/去水印等'],
      current: 0
    }
  },
  methods: {
    onClickItem(e) {
      this.current = e.currentIndex
    }
  }
}
</script>

<style lang="scss" scoped>
.cyberpunk-main {
  background-color: #0A0A0F;

  min-height: calc(100vh - 120px); /* ✅ 关键：减去顶部栏高度 */
  padding: 15px;
  color: #E0E0FF;
  font-family: 'Orbitron', 'Roboto Mono', monospace;
}

.header {
  padding: 15px 20px;
  background: rgba(10, 10, 15, 0.8);
  color: #ffffff;
  text-align: center;
  border-bottom: 1px solid #1a1a2e;
  box-shadow: 0 2px 10px rgba(0, 255, 255, 0.1);
  position: relative;
  overflow: hidden;
  margin-bottom: 20px;
  border-radius: 8px;
}

.header::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(0, 255, 255, 0.1), transparent);
  animation: shine 3s infinite;
}

@keyframes shine {
  0% { left: -100%; }
  100% { left: 100%; }
}

.subtitle {
  font-size: 14px;
  opacity: 0.8;
  display: block;
  color: #a0a0ff;
  text-shadow: 0 0 2px #a0a0ff;
}

.tool-container {
  display: flex;
  flex-direction: column;
  background-color: rgba(20, 20, 35, 0.85);
  border-radius: 10px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.5);
  border: 1px solid rgba(100, 100, 150, 0.1);
  overflow: hidden;
  position: relative;
  min-height: 0;
}

.tool-container::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 2px;
  // background: linear-gradient(90deg, #00FFFF, #FF00FF);
}

.content {
  padding: 15px;
  background-color: #0f0f1a;
  border-radius: 0 0 10px 10px;
  min-height: 300px;
}

::v-deep .uni-segmented-control {
  background-color: rgba(25, 25, 45, 0.9) !important;
  border-radius: 8px !important;
  padding: 6px !important;
  border: 1px solid rgba(100, 100, 150, 0.3) !important;
  box-shadow: inset 0 0 8px rgba(0, 0, 0, 0.4);
}

::v-deep .uni-segmented-control__item {
  color: #b0b0e0 !important;
  border: 1px solid rgba(80, 80, 120, 0.4) !important;
  background: rgba(35, 35, 60, 0.6) !important;
  margin: 0 3px !important;
  border-radius: 6px !important;
  transition: all 0.3s ease !important;
  font-weight: 500 !important;
  font-size: 13px !important;
  letter-spacing: 0.5px;
  box-shadow: 0 0 4px rgba(0, 0, 0, 0.3);
}

::v-deep .uni-segmented-control__item--active {
  background: linear-gradient(145deg, #00aaff, #0077ff) !important;
  color: #ffffff !important;
  border: 1px solid rgba(0, 200, 255, 0.7) !important;
  box-shadow: 0 0 12px rgba(0, 180, 255, 0.6), 
              inset 0 0 8px rgba(255, 255, 255, 0.3) !important;
  text-shadow: 0 0 4px rgba(255, 255, 255, 0.8);
  transform: translateY(-1px);
}

::v-deep .uni-segmented-control__item:not(.uni-segmented-control__item--active):hover {
  color: #e0e0ff !important;
  background: rgba(50, 50, 90, 0.8) !important;
  border: 1px solid rgba(100, 150, 255, 0.5) !important;
  box-shadow: 0 0 8px rgba(100, 150, 255, 0.3);
}
</style>



