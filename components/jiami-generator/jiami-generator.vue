<template>
  <view class="jiami-main">
    <view class="tool-title">对称加密解密工具</view>
    
    <!-- 加密算法选择 -->
    <view class="input-group">
      <text class="label">加密算法:</text>
	  <radio-group @change="selectAlgorithm"> 
      <view class="option-group">
        <label class="radio-label" v-for="algorithm in algorithms" :key="algorithm.value">
          <radio 
            :value="algorithm.value" 
            color="#5d2e8b" 
            :checked="selectedAlgorithm === algorithm.value" 
          />
          <text>{{ algorithm.label }}</text>
        </label>
      </view>
	  </radio-group>
    </view>

    <!-- 密钥输入 -->
    <view class="input-group" style="margin-right: 25px;">
      <text class="label">密钥 (可选):</text>
      <input 
        v-model="secretKey" 
        placeholder="请输入密钥..." 
        class="cyber-input"
      />
    </view>

    <!-- 输入区域 -->
    <view class="panel input-panel">
      <view class="panel-header">
        <text class="panel-title">输入文本</text>
      </view>
      <textarea
        class="data-textarea panel-content"
        maxlength="-1"
        v-model="inputText"
        :rows="inputRows"
        placeholder="请输入要加密或解密的文本..."
      />
    </view>

    <!-- 操作按钮区域 -->
    <view class="button-group">
      <button @click="encrypt" class="cyber-button">加密</button>
      <button @click="decrypt" class="cyber-button">解密</button>
      <button @click="copyResult" class="cyber-button">复制结果</button>
      <button @click="clearAll" class="cyber-button">清空</button>
    </view>

    <!-- 输出区域 -->
    <view class="panel output-panel">
      <view class="panel-header">
        <text class="panel-title">输出结果</text>
        <view v-if="outputStatus.message" :class="['status-message', outputStatus.type]">
          {{ outputStatus.message }}
        </view>
      </view>
      <scroll-view class="output-scroll-container panel-content" scroll-y>
        <textarea
          maxlength="-1"
          class="data-textarea output-textarea"
          v-model="outputText"
          :rows="outputRows"
          readonly
        />
      </scroll-view>
    </view>
  </view>
</template>

<script>
// import CryptoJS from '../../common/crypto-js.min.js'

export default {
  name: 'JiamiGenerator',
  data() {
    return {
      // 算法选项
      algorithms: [
        { label: 'AES', value: 'AES' },
        { label: 'DES', value: 'DES' },
        { label: 'RC4', value: 'RC4' },
        { label: 'Rabbit', value: 'Rabbit' },
        { label: 'TripleDES', value: 'TripleDES' },
        { label: 'SHA1', value: 'SHA1' },
        { label: 'SHA256', value: 'SHA256' },
        { label: 'SHA224', value: 'SHA224' },
        { label: 'SHA384', value: 'SHA384' },
        { label: 'SHA512', value: 'SHA512' },
        { label: 'HmacSHA1', value: 'HmacSHA1' },
        { label: 'HmacSHA256', value: 'HmacSHA256' },
        { label: 'HmacSHA224', value: 'HmacSHA224' },
        { label: 'HmacSHA384', value: 'HmacSHA384' },
        { label: 'HmacSHA512', value: 'HmacSHA512' }
      ],
      selectedAlgorithm: 'AES',  // 默认选择AES
      secretKey: '',             // 密钥
      inputText: '',             // 输入文本
      outputText: '',            // 输出文本
      inputRows: 8,
      outputRows: 8,
      outputStatus: {
        message: '',
        type: '' // 'success' or 'error'
      }
    }
  },
  methods: {
    // 选择算法
    selectAlgorithm(evt) {
	  for (let i = 0; i < this.algorithms.length; i++) {
		 if (this.algorithms[i].value === evt.detail.value) {
			 this.selectedAlgorithm = this.algorithms[i].value;
			 break;
		 }
	  }
    },

    // 加密
    encrypt() {
      if (!this.inputText) {
        this.showStatus('请输入要加密的文本', 'error')
        return
      }

      try {
        let result = ''
        
        switch (this.selectedAlgorithm) {
          case 'AES':
            result = CryptoJS.AES.encrypt(this.inputText, this.secretKey || 'defaultKey').toString()
            break
          case 'DES':
            result = CryptoJS.DES.encrypt(this.inputText, this.secretKey || 'defaultKey').toString()
            break
          case 'RC4':
            result = CryptoJS.RC4.encrypt(this.inputText, this.secretKey || 'defaultKey').toString()
            break
          case 'Rabbit':
            result = CryptoJS.Rabbit.encrypt(this.inputText, this.secretKey || 'defaultKey').toString()
            break
          case 'TripleDES':
            result = CryptoJS.TripleDES.encrypt(this.inputText, this.secretKey || 'defaultKey').toString()
            break
          case 'SHA1':
            result = CryptoJS.SHA1(this.inputText).toString()
            break
          case 'SHA256':
            result = CryptoJS.SHA256(this.inputText).toString()
            break
          case 'SHA224':
            result = CryptoJS.SHA224(this.inputText).toString()
            break
          case 'SHA384':
            result = CryptoJS.SHA384(this.inputText).toString()
            break
          case 'SHA512':
            result = CryptoJS.SHA512(this.inputText).toString()
            break
          case 'HmacSHA1':
            result = CryptoJS.HmacSHA1(this.inputText, this.secretKey || 'defaultKey').toString()
            break
          case 'HmacSHA256':
            result = CryptoJS.HmacSHA256(this.inputText, this.secretKey || 'defaultKey').toString()
            break
          case 'HmacSHA224':
            result = CryptoJS.HmacSHA224(this.inputText, this.secretKey || 'defaultKey').toString()
            break
          case 'HmacSHA384':
            result = CryptoJS.HmacSHA384(this.inputText, this.secretKey || 'defaultKey').toString()
            break
          case 'HmacSHA512':
            result = CryptoJS.HmacSHA512(this.inputText, this.secretKey || 'defaultKey').toString()
            break
          default:
            throw new Error('不支持的加密算法')
        }

        this.outputText = result
        this.showStatus('加密成功', 'success')
      } catch (error) {
        this.showStatus('加密失败: ' + error.message, 'error')
      }
    },

    // 解密
    decrypt() {
      if (!this.inputText) {
        this.showStatus('请输入要解密的文本', 'error')
        return
      }

      // SHA系列和HmacSHA系列是哈希算法，不可解密
      if (this.selectedAlgorithm.startsWith('SHA') || this.selectedAlgorithm.startsWith('Hmac')) {
        this.showStatus('SHA/HmacSHA系列为哈希算法，不可解密', 'error')
        return
      }

      try {
        let result = ''
        
        switch (this.selectedAlgorithm) {
          case 'AES':
            const aesBytes = CryptoJS.AES.decrypt(this.inputText, this.secretKey || 'defaultKey')
            result = aesBytes.toString(CryptoJS.enc.Utf8)
            break
          case 'DES':
            const desBytes = CryptoJS.DES.decrypt(this.inputText, this.secretKey || 'defaultKey')
            result = desBytes.toString(CryptoJS.enc.Utf8)
            break
          case 'RC4':
            const rc4Bytes = CryptoJS.RC4.decrypt(this.inputText, this.secretKey || 'defaultKey')
            result = rc4Bytes.toString(CryptoJS.enc.Utf8)
            break
          case 'Rabbit':
            const rabbitBytes = CryptoJS.Rabbit.decrypt(this.inputText, this.secretKey || 'defaultKey')
            result = rabbitBytes.toString(CryptoJS.enc.Utf8)
            break
          case 'TripleDES':
            const tripleDesBytes = CryptoJS.TripleDES.decrypt(this.inputText, this.secretKey || 'defaultKey')
            result = tripleDesBytes.toString(CryptoJS.enc.Utf8)
            break
          default:
            throw new Error('不支持的解密算法')
        }

        if (!result) {
          throw new Error('解密失败，可能是密钥错误')
        }

        this.outputText = result
        this.showStatus('解密成功', 'success')
      } catch (error) {
        this.showStatus('解密失败: ' + error.message, 'error')
      }
    },

    // 复制结果
    copyResult() {
      if (!this.outputText) {
        this.showStatus('没有可复制的内容', 'error')
        return
      }

      uni.setClipboardData({
        data: this.outputText,
        success: () => {
          this.showStatus('已复制到剪贴板', 'success')
        },
        fail: () => {
          this.showStatus('复制失败', 'error')
        }
      })
    },

    // 清空所有内容
    clearAll() {
      this.inputText = ''
      this.outputText = ''
      this.secretKey = ''
      this.outputStatus = { message: '', type: '' }
      this.showStatus('已清空所有内容', 'success')
    },

    // 显示状态信息
    showStatus(message, type) {
      this.outputStatus = { message, type }
      setTimeout(() => {
        this.outputStatus = { message: '', type: '' }
      }, 3000)
    }
  }
}
</script>

<style scoped>
.jiami-main {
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

.radio-label {
  display: flex;
  align-items: center;
  margin-right: 15px;
  cursor: pointer;
  font-size: 14px;
}

.radio-label radio {
  margin-right: 5px;
}

.cyber-input {
  width: 100%;
  padding: 12px;
 
  border: 1px solid #5a5a8a;
  border-radius: 6px;
  background-color: #1e1e2e;
  color: #e0e0e0;
  font-family: 'Courier New', monospace;
}

.button-group {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin: 20px 0;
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

.panel {
  margin-bottom: 20px;
  border: 1px solid #5a5a8a;
  border-radius: 6px;
  background-color: #1e1e2e;
  overflow: hidden;
}

.panel-header {
  padding: 10px 15px;
  background: linear-gradient(90deg, #2a2a3a, #1e1e2e);
  border-bottom: 1px solid #3a3a4a;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.panel-title {
  font-weight: bold;
  color: #bb86fc;
}

.status-message {
  font-size: 12px;
  padding: 3px 8px;
  border-radius: 4px;
  background-color: rgba(255, 255, 255, 0.1);
}

.status-message.success {
  color: #4caf50;
}

.status-message.error {
  color: #f44336;
}

.panel-content {
  width: 100%;
  padding: 0;
  margin: 0;
  border: none;
  outline: none;
  resize: none;
}

.data-textarea {
  background-color: #252536;
  color: #e0e0e0;
  padding: 15px;
  font-family: 'Courier New', monospace;
  font-size: 14px;
  min-height: 150px;
  width: 100%;
  box-sizing: border-box;
}

.output-textarea {
  background-color: #2a2a3a;
}
</style>