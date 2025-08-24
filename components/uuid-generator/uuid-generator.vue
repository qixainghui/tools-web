<template>
  <view class="uuid-main">
    <view class="tool-title">UUID生成器</view>
    
    <view class="input-group">
      <text class="label">生成数量:</text>
      <view class="slider-container">
        <!-- slider 绑定 :value，并监听 change 事件 -->
        <slider
          :value="count"
          @change="handleSliderChange"
          min="1"
          max="10000"
          step="1"
          activeColor="#5a5a8a"
          backgroundColor="#3a3a4a"
          block-size="16"
          show-value
        />
        <!-- input 使用 v-model 双向绑定 count -->
        <input 
          type="number" 
		  v-model="count"
          class="cyber-input"
          @input="handleInputChange"
          @blur="handleInputBlur"
          min="1"
          max="10000"
        />
      </view>
    </view>
    
    <view class="button-group">
      <button @click="generateUUID" class="cyber-button">生成UUID</button>
      <button @click="copyAll" class="cyber-button">复制全部</button>
      <!-- 新增：导出按钮（仅新增，不修改其他） -->
      <button @click="exportToFile" class="cyber-button">导出文件</button>
    </view>
    
    <view class="result-container">
      <scroll-view scroll-y class="scroll-wrapper" v-if="uuidList.length > 0">
        <view 
          class="result-item" 
          v-for="(item, index) in uuidList" 
          :key="index"
        >
          <text class="index">{{ index + 1 }}.</text>
          <text class="uuid-text">{{ item }}</text>
          <button @click="copySingle(item)" class="copy-btn">复制</button>
        </view>
      </scroll-view>
      <view class="empty-placeholder" v-else>
        <text>点击"生成UUID"按钮开始生成</text>
      </view>
    </view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      count: 1,
      uuidList: []
    }
  },
  methods: {
    // 滑块变化时更新 count
    handleSliderChange(e) {
      this.count = e.detail.value;
    },

    // 输入框输入时校验并更新 count
    handleInputChange(e) {
      let value = Number(e.detail.value.trim());
      if (isNaN(value)) value = 1;
      this.count = Math.max(1, Math.min(10000, value));
    },

    // 输入框失焦时再次校正（防止非法输入残留）
    handleInputBlur(e) {
      let value = Number(e.detail.value.trim());
      if (isNaN(value)) value = 1;
      value = Math.max(1, Math.min(10000, value));
      if (value !== this.count) {
        this.count = value;
      }
    },

    // 生成 UUID 列表
    generateUUID() {
      if (this.count < 1 || this.count > 10000) {
        uni.showToast({
          title: '数量必须在1-10000之间',
          icon: 'none'
        });
        return;
      }
      
      this.uuidList = [];
      for (let i = 0; i < this.count; i++) {
        const uuid = 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, function(c) {
          const r = Math.random() * 16 | 0;
          const v = c === 'x' ? r : (r & 0x3 | 0x8);
          return v.toString(16);
        });
        this.uuidList.push(uuid);
      }
    },

    // 复制单个 UUID
    copySingle(uuid) {
      uni.setClipboardData({
        data: uuid,
        success: () => {
          uni.showToast({
            title: '已复制到剪贴板',
            icon: 'success'
          });
        }
      });
    },

    // 复制全部 UUID
    copyAll() {
      if (this.uuidList.length === 0) {
        uni.showToast({
          title: '没有可复制的内容',
          icon: 'none'
        });
        return;
      }
      
      const allUUIDs = this.uuidList.join('\n');
      uni.setClipboardData({
        data: allUUIDs,
        success: () => {
          uni.showToast({
            title: `已复制${this.uuidList.length}条UUID`,
            icon: 'success'
          });
        }
      });
    },

    // >>>>>>>>>>>>>>>>>>>>>>>>>> 新增方法：导出文件 <<<<<<<<<<<<<<<<<<<<<<<<<<
    exportToFile() {
      if (this.uuidList.length === 0) {
        uni.showToast({
          title: '没有可导出的内容',
          icon: 'none'
        });
        return;
      }

      const content = this.uuidList.join('\n');
      const fileName = `UUIDs_${new Date().toISOString().slice(0, 10)}_${this.uuidList.length}.txt`;

      // H5 平台：使用 Blob 下载
        const blob = new Blob([content], { type: 'text/plain;charset=utf-8' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = fileName;
        a.click();
        URL.revokeObjectURL(url);
        uni.showToast({ title: '已导出', icon: 'success', duration: 1500 });

    }
    // >>>>>>>>>>>>>>>>>>>>>>>>>> 新增结束 <<<<<<<<<<<<<<<<<<<<<<<<<<
  }
}
</script>

<style lang="scss" scoped>
.uuid-main {
  padding: 20px;
  border: 1px solid #3a3a4a;
  border-radius: 6px;
  margin-bottom: 15px;
  background: rgba(20, 20, 30, 0.9);
  display: flex;
  flex-direction: column;
  height: 100%;
}

.tool-title {
  color: #e0e0ff;
  margin-bottom: 20px;
  font-size: 18px;
  font-weight: 500;
  text-align: center;
}

.input-group {
  display: flex;
  align-items: center;
  margin-bottom: 20px;
  flex-wrap: wrap;
  gap: 10px;
  
  .label {
    color: #a0a0c0;
    font-size: 14px;
    min-width: 80px;
  }
  
  .slider-container {
    display: flex;
    flex-direction: column;
    gap: 10px;
    width: 100%;
    margin-top: 10px;
    
    .cyber-input {
      width: 100px;
      margin-left: auto;
      background: rgba(30, 30, 40, 0.8);
      color: #e0e0ff;
      border: 1px solid #4a4a6a;
      padding: 10px 12px;
      border-radius: 4px;
      text-align: center;
      
      &:focus {
        outline: none;
        border-color: #5a5a8a;
      }
    }
  }
}

.button-group {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
  flex-wrap: wrap;
  
  .cyber-button {
    background: rgba(40, 40, 60, 0.8);
    color: #e0e0ff;
    border: 1px solid #4a4a6a;
    padding: 10px 20px;
    border-radius: 4px;
    flex: 1;
    transition: background 0.2s ease;
    
    &:active {
      background: rgba(60, 60, 80, 0.8);
    }
  }
}

.result-container {
  border: 1px solid #3a3a4a;
  border-radius: 6px;
  background: rgba(20, 20, 30, 0.8);
  flex: 1;
  min-height: 200px;
  display: flex;
  flex-direction: column;
  
  .scroll-wrapper {
    flex: 1;
    max-height: 100%;
    padding: 5px;
  }
  
  .empty-placeholder {
    flex: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    color: #a0a0c0;
    font-size: 14px;
  }
}

.result-item {
  display: flex;
  align-items: center;
  padding: 10px;
  border-bottom: 1px solid #3a3a4a;
  
  &:last-child {
    border-bottom: none;
  }
  
  .index {
    color: #a0a0c0;
    width: 30px;
    font-size: 12px;
    flex-shrink: 0;
  }
  
  .uuid-text {
    flex: 1;
    color: #e0e0ff;
    font-family: 'Roboto Mono', monospace;
    font-size: 13px;
    word-break: break-all;
    padding: 0 10px;
  }
  
  .copy-btn {
    background: rgba(40, 40, 60, 0.8);
    color: #e0e0ff;
    border: 1px solid #4a4a6a;
    padding: 5px 10px;
    border-radius: 3px;
    font-size: 12px;
    flex-shrink: 0;
    
    &:active {
      background: rgba(60, 60, 80, 0.8);
    }
  }
}

// 响应式优化
@media (max-width: 768px) {
  .input-group {
    .label {
      width: 100%;
      margin-bottom: 5px;
    }
    
    .cyber-input {
      margin-right: 0;
      margin-bottom: 10px;
    }
  }
  
  .button-group {
    .cyber-button {
      flex: 1 0 45%;
    }
  }
  
  .result-item {
    flex-wrap: wrap;
    
    .uuid-text {
      order: 3;
      width: 100%;
      padding: 5px 0 5px 40px;
    }
  }
}
</style>