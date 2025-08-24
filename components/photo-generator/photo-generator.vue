<template>
  <view class="photo-main">
    <view class="tool-title">图片处理工具</view>
    
    <!-- 功能选择 -->
    <view class="input-group">
      <text class="label">选择功能:</text>
      <radio-group @change="selectFunction">
        <view class="option-group">
          <label class="radio-label" v-for="func in functions" :key="func.value">
            <radio 
              :value="func.value" 
              color="#5d2e8b" 
              :checked="selectedFunction === func.value"
            />
            <text>{{ func.label }}</text>
          </label>
        </view>
      </radio-group>
    </view>

    <!-- 文件选择 -->
    <view class="input-group">
      <text class="label">选择图片:</text>
      <button @click="chooseImage" class="cyber-button file-button">
        <uni-icons type="image" size="20" color="#d4d5db"></uni-icons>
        选择图片文件
      </button>
      <text v-if="imagePath" class="file-name">{{ fileName }}</text>
    </view>

    <!-- 功能特定选项 -->
    <view class="input-group" v-if="selectedFunction === 'styleTransfer'">
      <text class="label">风格选择:</text>
      <radio-group @change="selectStyle">
        <view class="option-group">
          <label class="radio-label" v-for="style in styles" :key="style.value">
            <radio 
              :value="style.value" 
              color="#5d2e8b" 
              :checked="selectedStyle === style.value"
            />
            <text>{{ style.label }}</text>
          </label>
        </view>
      </radio-group>
    </view>

    <view class="input-group" v-if="selectedFunction === 'backgroundReplace'">
      <text class="label">背景颜色:</text>
      <view class="color-picker">
        <view 
          v-for="color in backgroundColors" 
          :key="color.value"
          class="color-option"
          :class="{ selected: selectedBackgroundColor === color.value }"
          :style="{ backgroundColor: color.value }"
          @click="selectBackgroundColor(color.value)"
        ></view>
        <input 
          type="text" 
          v-model="selectedBackgroundColor" 
          placeholder="#RRGGBB" 
          class="cyber-input color-input"
        />
      </view>
    </view>

    <!-- 预览区域 -->
    <view class="preview-container">
      <view class="panel">
        <view class="panel-header">
          <text class="panel-title">原图预览</text>
        </view>
        <view class="preview-content">
          <image 
            v-if="imagePath" 
            :src="imagePath" 
            mode="aspectFit" 
            class="preview-image"
          />
          <view v-else class="placeholder">
            <uni-icons type="image" size="40" color="#5a5a8a"></uni-icons>
            <text class="placeholder-text">请选择图片</text>
          </view>
        </view>
      </view>

      <view class="arrow-container">
        <uni-icons type="arrowright" size="30" color="#bb86fc"></uni-icons>
      </view>

      <view class="panel">
        <view class="panel-header">
          <text class="panel-title">处理结果</text>
        </view>
        <view class="preview-content">
          <image 
            v-if="processedImage" 
            :src="processedImage" 
            mode="aspectFit" 
            class="preview-image"
          />
          <view v-else class="placeholder">
            <uni-icons type="image" size="40" color="#5a5a8a"></uni-icons>
            <text class="placeholder-text">处理后图片将显示在这里</text>
          </view>
        </view>
      </view>
    </view>

    <!-- Base64结果展示 -->
    <view class="panel" v-if="base64Result && selectedFunction === 'toBase64'">
      <view class="panel-header">
        <text class="panel-title">Base64结果</text>
      </view>
      <view class="base64-content">
        <textarea 
          class="base64-textarea"
          v-model="base64Result"
          readonly
        ></textarea>
      </view>
    </view>

    <!-- 操作按钮 -->
    <view class="button-group">
      <button @click="processImage" class="cyber-button" :disabled="!imagePath">
        {{ getProcessButtonText() }}
      </button>
      <button @click="downloadImage" class="cyber-button" :disabled="!processedImage">
        下载图片
      </button>
      <button @click="copyBase64" class="cyber-button" :disabled="!base64Result || selectedFunction !== 'toBase64'">
        复制Base64
      </button>
      <button @click="clearAll" class="cyber-button">
        清空
      </button>
    </view>

    <!-- 状态信息 -->
    <view v-if="outputStatus.message" :class="['status-message', outputStatus.type]">
      {{ outputStatus.message }}
    </view>
  </view>
</template>

<script>
import {api_base_url} from "../../common/common.js"

export default {
  name: 'PhotoGenerator',
  data() {
    return {
      // 功能选项
      functions: [
        { label: '图片转Base64', value: 'toBase64' },
        { label: '图片去水印', value: 'removeWatermark' },
        { label: '图片变清晰', value: 'enhance' },
        { label: '智能抠图', value: 'removeBackground' },
        { label: '风格转换', value: 'styleTransfer' },
        { label: '背景替换', value: 'backgroundReplace' },
        { label: '转动漫风格', value: 'animeStyle' }
      ],
      selectedFunction: 'toBase64',  // 默认功能
      imagePath: '',                 // 原图路径
      fileName: '',                  // 文件名
      processedImage: '',            // 处理后的图片
      outputStatus: {
        message: '',
        type: '' // 'success' or 'error'
      },
      // 风格转换选项
      styles: [
        { label: '油画', value: 'oil' },
        { label: '素描', value: 'sketch' },
        { label: '水彩', value: 'watercolor' },
        { label: '卡通', value: 'cartoon' }
      ],
      selectedStyle: 'oil',
      // 背景颜色选项
      backgroundColors: [
        { value: '#FFFFFF' },
        { value: '#000000' },
        { value: '#FF0000' },
        { value: '#00FF00' },
        { value: '#0000FF' },
        { value: '#FFFF00' }
      ],
      selectedBackgroundColor: '#FFFFFF',
      // Base64结果存储
      base64Result: '',
      // API地址
      apiBaseUrl: api_base_url,
      // 存储图片的Base64数据
      imageBase64Data: '',
      // 请求令牌
      requestToken: ''
    }
  },
  methods: {
    // 选择功能
    selectFunction(e) {
      this.selectedFunction = e.detail.value
      // 重置处理结果
      this.processedImage = ''
      this.base64Result = ''
    },

    // 选择风格
    selectStyle(e) {
      this.selectedStyle = e.detail.value
    },

    // 选择背景颜色
    selectBackgroundColor(value) {
      this.selectedBackgroundColor = value
    },

    // 选择图片
    chooseImage() {
      uni.chooseImage({
        count: 1,
        sizeType: ['original', 'compressed'],
        sourceType: ['album', 'camera'],
        success: (res) => {
          this.imagePath = res.tempFilePaths[0]
          this.fileName = res.tempFiles[0].name || '未命名图片'
          // 重置处理结果
          this.processedImage = ''
          this.base64Result = ''
          
          // 获取图片的Base64数据
          this.getImageBase64Data(res.tempFilePaths[0])
          
          this.showStatus('图片选择成功', 'success')
        },
        fail: (err) => {
          console.error('选择图片失败:', err)
          this.showStatus('选择图片失败: ' + (err.errMsg || '未知错误'), 'error')
        }
      })
    },

    // 获取图片Base64数据
    getImageBase64Data(filePath) {
      // #ifdef H5
      // 在H5平台，直接使用canvas将图片转换为Base64
      const canvas = document.createElement('canvas')
      const ctx = canvas.getContext('2d')
      const img = new Image()
      img.crossOrigin = 'Anonymous'
      img.onload = () => {
        canvas.width = img.width
        canvas.height = img.height
        ctx.drawImage(img, 0, 0)
        try {
          const dataURL = canvas.toDataURL('image/png')
          // 移除data:image/*;base64,前缀
          this.imageBase64Data = dataURL.split(',')[1] || dataURL
        } catch (e) {
          console.error('Canvas转Base64失败:', e)
          this.showStatus('图片处理失败: ' + e.message, 'error')
        }
      }
      img.onerror = (e) => {
        console.error('图片加载失败:', e)
        this.showStatus('图片加载失败', 'error')
      }
      img.src = filePath
      // #endif
      
      // #ifndef H5
      // 在非H5平台使用uni.getFileSystemManager
      const fsm = uni.getFileSystemManager()
      fsm.readFile({
        filePath: filePath,
        encoding: 'base64',
        success: (res) => {
          this.imageBase64Data = res.data
        },
        fail: (err) => {
          console.error('读取文件失败:', err)
          this.showStatus('读取文件失败: ' + (err.errMsg || '未知错误'), 'error')
        }
      })
      // #endif
    },

    // 生成请求令牌
    generateRequestToken() {
      const timestamp = Date.now().toString()
      const secretKey = 'PoXHwFeop4QQu2DA6xkK'
      // 使用AES加密时间戳作为令牌
      const encrypted = CryptoJS.AES.encrypt(timestamp, secretKey).toString()
      return encrypted
    },

    // 处理图片
    async processImage() {
      if (!this.imagePath) {
        this.showStatus('请先选择图片', 'error')
        return
      }

      if (!this.imageBase64Data) {
        this.showStatus('图片数据读取中，请稍后再试', 'error')
        // 重新尝试获取图片数据
        this.getImageBase64Data(this.imagePath)
        return
      }

      this.showStatus('正在处理图片...', 'success')
      
      try {
        // 生成请求令牌
        this.requestToken = this.generateRequestToken()
        
        // 构造请求参数
        const requestData = {
          function: this.selectedFunction,
          image: this.imageBase64Data,
          style: this.selectedStyle,
          backgroundColor: this.selectedBackgroundColor,
          token: this.requestToken // 添加令牌验证
        }
        
        // 调用后端API
        uni.request({
          url: this.apiBaseUrl + '/image/process',
          method: 'POST',
          header: {
            'Content-Type': 'application/json',
            'X-Request-Token': this.requestToken // 在请求头中也添加令牌
          },
          data: requestData,
      success: (res) => {
        console.log(res)
        const result = res.data
        
        if (result.success) {
          if (this.selectedFunction === 'toBase64') {
            // Base64功能直接显示结果
            this.base64Result = result.data
            this.showStatus('图片已转换为Base64', 'success')
          } else {
            // 其他功能显示处理后的图片
            this.processedImage = `data:image/png;base64,${result.data}`
            this.showStatus(this.getSuccessMessage(), 'success')
          }
        } else {
          throw new Error(result.message || '处理失败')
        }
      },
      fail: (err) => {
        console.error('请求失败:', err);
        this.showStatus('处理图片失败: ' + (err.errMsg || '网络错误'), 'error');
      }
        })
        
       

      } catch (error) {
        console.error('处理图片失败:', error)
        this.showStatus('处理图片失败: ' + (error.message || '未知错误'), 'error')
      }
    },

    // 获取成功消息
    getSuccessMessage() {
      switch (this.selectedFunction) {
        case 'removeWatermark':
          return '水印已移除'
        case 'enhance':
          return '图片已增强清晰度'
        case 'removeBackground':
          return '背景已移除'
        case 'styleTransfer':
          return `已应用${this.getSelectedStyleLabel()}风格`
        case 'backgroundReplace':
          return '背景已替换'
        case 'animeStyle':
          return '已转换为动漫风格'
        default:
          return '图片处理完成'
      }
    },

    // 获取选中的风格标签
    getSelectedStyleLabel() {
      const style = this.styles.find(s => s.value === this.selectedStyle)
      return style ? style.label : ''
    },

    // 获取处理按钮文本
    getProcessButtonText() {
      switch (this.selectedFunction) {
        case 'toBase64':
          return '转为Base64'
        case 'removeWatermark':
          return '去除水印'
        case 'enhance':
          return '增强清晰度'
        case 'removeBackground':
          return '智能抠图'
        case 'styleTransfer':
          return '转换风格'
        case 'backgroundReplace':
          return '替换背景'
        case 'animeStyle':
          return '转动漫风格'
        default:
          return '处理图片'
      }
    },

    // 下载图片
    downloadImage() {
      if (!this.processedImage) {
        this.showStatus('没有可下载的图片', 'error')
        return
      }

      // 提取Base64数据
      const base64Data = this.processedImage.split(',')[1]
      
      // #ifdef H5
      // H5平台使用浏览器下载
      try {
        const link = document.createElement('a')
        link.href = this.processedImage
        link.download = 'processed_image.png'
        document.body.appendChild(link)
        link.click()
        document.body.removeChild(link)
        this.showStatus('图片已开始下载', 'success')
      } catch (err) {
        this.showStatus('下载失败: ' + err.message, 'error')
      }
      // #endif
      
      // #ifndef H5
      // 非H5平台使用uni-app文件系统
      const fsm = uni.getFileSystemManager ? uni.getFileSystemManager() : uni.requireGlobalObject('getFileSystemManager')()
      const filePath = `${uni.env.USER_DATA_PATH}/processed_image.png`
      
      fsm.writeFile({
        filePath: filePath,
        data: base64Data,
        encoding: 'base64',
        success: () => {
          // 保存到相册
          uni.saveImageToPhotosAlbum({
            filePath: filePath,
            success: () => {
              this.showStatus('图片已保存到相册', 'success')
            },
            fail: (err) => {
              this.showStatus('保存图片失败: ' + err.errMsg, 'error')
            }
          })
        },
        fail: (err) => {
          this.showStatus('写入文件失败: ' + err.errMsg, 'error')
        }
      })
      // #endif
    },

    // 复制Base64
    copyBase64() {
      if (!this.base64Result) {
        this.showStatus('没有可复制的内容', 'error')
        return
      }

      if (this.selectedFunction !== 'toBase64') {
        this.showStatus('当前功能不是Base64转换', 'error')
        return
      }

      uni.setClipboardData({
        data: this.base64Result,
        success: () => {
          this.showStatus('Base64已复制到剪贴板', 'success')
        },
        fail: () => {
          this.showStatus('复制失败', 'error')
        }
      })
    },

    // 清空所有内容
    clearAll() {
      this.imagePath = ''
      this.fileName = ''
      this.processedImage = ''
      this.base64Result = ''
      this.imageBase64Data = ''
      this.requestToken = ''
      this.outputStatus = { message: '', type: '' }
      this.showStatus('已清空所有内容', 'success')
    },

    // 显示状态信息
    showStatus(message, type) {
      this.outputStatus = { message, type }
      setTimeout(() => {
        // 不自动清除成功消息，只清除错误消息
        if (type === 'error') {
          this.outputStatus = { message: '', type: '' }
        }
      }, 3000)
    }
  }
}
</script>

<style scoped>
.photo-main {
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

.file-button {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  width: 100%;
}

.file-name {
  display: block;
  margin-top: 10px;
  font-size: 12px;
  color: #a0a0a0;
  word-break: break-all;
}

.color-picker {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
}

.color-option {
  width: 30px;
  height: 30px;
  border-radius: 50%;
  cursor: pointer;
  border: 2px solid transparent;
}

.color-option.selected {
  border-color: #bb86fc;
  box-shadow: 0 0 5px rgba(187, 134, 252, 0.8);
}

.color-input {
  flex: 1;
  min-width: 120px;
}

.preview-container {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin: 20px 0;
}

.panel {
  flex: 1;
  min-width: 200px;
  border: 1px solid #5a5a8a;
  border-radius: 6px;
  background-color: #1e1e2e;
  overflow: hidden;
}

.panel-header {
  padding: 10px 15px;
  background: linear-gradient(90deg, #2a2a3a, #1e1e2e);
  border-bottom: 1px solid #3a3a4a;
}

.panel-title {
  font-weight: bold;
  color: #bb86fc;
}

.preview-content {
  padding: 15px;
  min-height: 200px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.base64-content {
  padding: 15px;
}

.base64-textarea {
  width: 100%;
  min-height: 100px;
  background-color: #252536;
  color: #e0e0e0;
  border: 1px solid #5a5a8a;
  border-radius: 4px;
  padding: 10px;
  font-family: 'Courier New', monospace;
  font-size: 12px;
  resize: vertical;
}

.preview-image {
  max-width: 100%;
  max-height: 200px;
}

.placeholder {
  text-align: center;
  color: #5a5a8a;
}

.placeholder-text {
  display: block;
  margin-top: 10px;
  font-size: 14px;
}

.arrow-container {
  display: flex;
  align-items: center;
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
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 5px;
}

.cyber-button:hover:not(:disabled) {
  background: linear-gradient(145deg, #1c1c1c, #252525);
  color: #d8b5ff;
  transform: translateY(-2px);
}

.cyber-button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  transform: none;
}

.cyber-button:active:not(:disabled) {
  transform: translateY(0);
}

.status-message {
  padding: 10px;
  border-radius: 6px;
  text-align: center;
  margin: 10px 0;
  font-weight: bold;
}

.status-message.success {
  background-color: rgba(76, 175, 80, 0.2);
  color: #4caf50;
  border: 1px solid #4caf50;
}

.status-message.error {
  background-color: rgba(244, 67, 54, 0.2);
  color: #f44336;
  border: 1px solid #f44336;
}

@media (max-width: 768px) {
  .preview-container {
    flex-direction: column;
  }
  
  .arrow-container {
    transform: rotate(90deg);
  }
}
</style> 