<template>
  <view class="password-main">
    <view class="tool-title">密码生成器</view>
    
    <!-- 字符类型选择 -->
    <view class="input-group">
      <text class="label">字符类型:</text>
      <view class="option-group">
        <label class="checkbox-label" v-for="type in charTypes" :key="type.value">
          <checkbox 
            :value="type.value" 
            color="#5d2e8b" 
            :checked="type.checked" 
            @click="toggleCharType(type.value)"
          />
          <text>{{ type.label }}</text>
        </label>
      </view>
    </view>

    <!-- 密码长度 -->
    <view class="input-group">
      <text class="label">密码长度:</text>
      <view class="slider-container">
        <slider
          :value="length"
          @change="handleLengthChange"
          min="1"
          max="128"
          step="1"
          activeColor="#5a5a8a"
          backgroundColor="#3a3a4a"
          block-size="16"
          show-value
        />
        <input 
          type="number" 
          v-model="length"
          class="cyber-input"
          @input="handleLengthInput"
          @blur="handleLengthBlur"
          min="1"
          max="128"
        />
      </view>
    </view>

    <!-- 生成数量 -->
    <view class="input-group">
      <text class="label">生成数量:</text>
      <view class="slider-container">
        <slider
          :value="count"
          @change="handleCountChange"
          min="1"
          max="1000"
          step="1"
          activeColor="#5a5a8a"
          backgroundColor="#3a3a4a"
          block-size="16"
          show-value
        />
        <input 
          type="number" 
          v-model="count"
          class="cyber-input"
          @input="handleCountInput"
          @blur="handleCountBlur"
          min="1"
          max="1000"
        />
      </view>
    </view>

    <!-- 操作按钮 -->
    <view class="button-group">
      <button @click="generatePasswords" class="cyber-button">生成密码</button>
      <button @click="copyAll" class="cyber-button">复制全部</button>
      <button @click="exportToFile" class="cyber-button">导出文件</button>
      <button @click="clearResults" class="cyber-button">清空结果</button>
    </view>

    <!-- 结果展示区域 -->
    <view class="result-container">
      <scroll-view scroll-y class="scroll-wrapper" v-if="passwordList.length > 0">
        <view 
          class="result-item" 
          v-for="(password, index) in passwordList" 
          :key="index"
        >
          <text class="index">{{ index + 1 }}.</text>
          <text class="password-text">{{ password }}</text>
          <button @click="copySingle(password)" class="copy-btn">复制</button>
        </view>
      </scroll-view>
      <view class="empty-placeholder" v-else>
        <text>点击"生成密码"按钮开始生成</text>
      </view>
    </view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      // 字符类型选项
      charTypes: [
        { label: '数字 (0-9)', value: 'digits', checked: true },
        { label: '小写字母 (a-z)', value: 'lowercase', checked: true },
        { label: '大写字母 (A-Z)', value: 'uppercase', checked: true },
        { label: '标点符号 (!@#$...)', value: 'symbols', checked: true }
      ],
      length: 12,     // 密码长度
      count: 10,       // 生成数量
      passwordList: [] // 生成的密码列表
    }
  },
  methods: {
    // 切换字符类型选择
    toggleCharType(value) {
      const type = this.charTypes.find(t => t.value === value);
      if (type) {
        type.checked = !type.checked;
      }
    },

    // 密码长度滑块变化
    handleLengthChange(e) {
      this.length = e.detail.value;
    },

    // 密码长度输入框输入
    handleLengthInput(e) {
      let value = Number(e.detail.value.trim());
      if (isNaN(value)) value = 1;
      this.length = Math.max(1, Math.min(128, value));
    },

    // 密码长度输入框失焦
    handleLengthBlur(e) {
      let value = Number(e.detail.value.trim());
      if (isNaN(value)) value = 1;
      value = Math.max(1, Math.min(128, value));
      if (value !== this.length) {
        this.length = value;
      }
    },

    // 生成数量滑块变化
    handleCountChange(e) {
      this.count = e.detail.value;
    },

    // 生成数量输入框输入
    handleCountInput(e) {
      let value = Number(e.detail.value.trim());
      if (isNaN(value)) value = 1;
      this.count = Math.max(1, Math.min(1000, value));
    },

    // 生成数量输入框失焦
    handleCountBlur(e) {
      let value = Number(e.detail.value.trim());
      if (isNaN(value)) value = 1;
      value = Math.max(1, Math.min(1000, value));
      if (value !== this.count) {
        this.count = value;
      }
    },

    // 生成密码
    generatePasswords() {
      // 检查是否至少选择了一种字符类型
      const selectedTypes = this.charTypes.filter(t => t.checked);
      if (selectedTypes.length === 0) {
        uni.showToast({
          title: '请至少选择一种字符类型',
          icon: 'none'
        });
        return;
      }

      // 检查参数有效性
      if (this.count < 1 || this.count > 1000) {
        uni.showToast({
          title: '生成数量必须在1-1000之间',
          icon: 'none'
        });
        return;
      }

      if (this.length < 1 || this.length > 128) {
        uni.showToast({
          title: '密码长度必须在1-128之间',
          icon: 'none'
        });
        return;
      }

      // 构建字符集
      let charset = '';
      if (this.charTypes[0].checked) charset += '0123456789';
      if (this.charTypes[1].checked) charset += 'abcdefghijklmnopqrstuvwxyz';
      if (this.charTypes[2].checked) charset += 'ABCDEFGHIJKLMNOPQRSTUVWXYZ';
      if (this.charTypes[3].checked) charset += '!@#$%^&*()_+-=[]{}|;:,.<>?';

      // 检查字符集是否为空
      if (charset.length === 0) {
        uni.showToast({
          title: '字符集不能为空',
          icon: 'none'
        });
        return;
      }

      // 生成密码
      this.passwordList = [];
      for (let i = 0; i < this.count; i++) {
        let password = '';
        // 确保每种选中的字符类型至少出现一次
        if (this.length >= selectedTypes.length) {
          // 添加每种选中的字符类型的一个字符
          for (const type of selectedTypes) {
            if (type.value === 'digits') {
              password += '0123456789'.charAt(Math.floor(Math.random() * 10));
            } else if (type.value === 'lowercase') {
              password += 'abcdefghijklmnopqrstuvwxyz'.charAt(Math.floor(Math.random() * 26));
            } else if (type.value === 'uppercase') {
              password += 'ABCDEFGHIJKLMNOPQRSTUVWXYZ'.charAt(Math.floor(Math.random() * 26));
            } else if (type.value === 'symbols') {
              const symbols = '!@#$%^&*()_+-=[]{}|;:,.<>?';
              password += symbols.charAt(Math.floor(Math.random() * symbols.length));
            }
          }
        }

        // 填充剩余长度
        for (let j = password.length; j < this.length; j++) {
          password += charset.charAt(Math.floor(Math.random() * charset.length));
        }

        // 打乱密码字符顺序
        password = password.split('').sort(() => Math.random() - 0.5).join('');
        this.passwordList.push(password);
      }

      // 提示生成成功
      uni.showToast({
        title: `成功生成${this.count}个密码`,
        icon: 'success'
      });
    },

    // 复制单个密码
    copySingle(text) {
      uni.setClipboardData({
        data: text,
        success: () => {
          uni.showToast({
            title: '已复制到剪贴板',
            icon: 'success'
          });
        }
      });
    },

    // 复制全部密码
    copyAll() {
      if (this.passwordList.length === 0) {
        uni.showToast({
          title: '没有可复制的内容',
          icon: 'none'
        });
        return;
      }

      const text = this.passwordList.join('\n');
      uni.setClipboardData({
        data: text,
        success: () => {
          uni.showToast({
            title: `已复制${this.passwordList.length}个密码`,
            icon: 'success'
          });
        }
      });
    },

    // 导出到文件
    exportToFile() {
      if (this.passwordList.length === 0) {
        uni.showToast({
          title: '没有可导出的内容',
          icon: 'none'
        });
        return;
      }

      const content = this.passwordList.join('\n');
      const date = new Date().toISOString().slice(0, 10);
      const filename = `passwords_${date}.txt`;

      // 使用 uni.downloadFile 方式导出
      const blob = new Blob([content], { type: 'text/plain' });
      const url = URL.createObjectURL(blob);
      
      // 创建隐藏的下载链接并触发下载
      const link = document.createElement('a');
      link.href = url;
      link.download = filename;
      document.body.appendChild(link);
      link.click();
      document.body.removeChild(link);
      URL.revokeObjectURL(url);

      uni.showToast({
        title: '导出成功',
        icon: 'success'
      });
    },

    // 清空结果
    clearResults() {
      this.passwordList = [];
      uni.showToast({
        title: '已清空结果',
        icon: 'success'
      });
    }
  }
}
</script>

<style scoped>
.password-main {
  padding: 20px;
  color: #e0e0e0;
}

.tool-title {
  font-size: 20px;
  font-weight: bold;
  text-align: center;
  margin-bottom: 20px;
  color: #dad7f9;
  text-shadow: 0 0 5px rgba(208, 198, 255, 0.5);
}

.input-group {
  margin-bottom: 20px;
}

.label {
  display: block;
  margin-bottom: 10px;
  font-weight: bold;
  color: #bb86fc;
}

.option-group {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.checkbox-label {
  display: flex;
  align-items: center;
  margin-right: 15px;
  cursor: pointer;
  font-size: 14px;
}

.checkbox-label checkbox {
  margin-right: 5px;
}

.slider-container {
  display: flex;
  align-items: center;
  gap: 10px;
}

.slider-container slider {
  flex: 1;
}

.cyber-input {
  width: 80px;
  padding: 8px 12px;
  border: 1px solid #5a5a8a;
  border-radius: 4px;
  background-color: #1e1e2e;
  color: #e0e0e0;
  text-align: center;
}

.button-group {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 20px;
}

.cyber-button {
  flex: 1;
  min-width: 100px;
  padding: 10px;
  background: linear-gradient(145deg, #151515, #1c1c1c);
  color: #d4d5db;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 0 3px rgba(185, 189, 255, 0.7), 0 0 4px rgba(205, 187, 245, 0.4),
    inset 0 0 3px rgba(93, 93, 139, 0.3);
  font-family: 'Courier New', monospace;
}

.cyber-button:hover {
  background: linear-gradient(145deg, #1c1c1c, #252525);
  color: #d8b5ff;
  transform: translateY(-2px);
}

.cyber-button:active {
  transform: translateY(0);
}

.result-container {
  margin-top: 20px;
  border: 1px solid #5a5a8a;
  border-radius: 6px;
  background-color: #1e1e2e;
  min-height: 200px;
}

.scroll-wrapper {
  max-height: 300px;
}

.result-item {
  display: flex;
  align-items: center;
  padding: 10px;
  border-bottom: 1px solid #3a3a4a;
}

.result-item:last-child {
  border-bottom: none;
}

.index {
  width: 30px;
  color: #bb86fc;
  font-size: 12px;
}

.password-text {
  flex: 1;
  padding: 0 10px;
  word-break: break-all;
  font-family: 'Courier New', monospace;
}

.copy-btn {
  padding: 5px 10px;
  background: linear-gradient(145deg, #151515, #1c1c1c);
  color: #d4d5db;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 12px;
}

.empty-placeholder {
  padding: 40px 20px;
  text-align: center;
  color: #a0a0a0;
}
</style>