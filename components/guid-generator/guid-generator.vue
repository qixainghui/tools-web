<template>
  <view class="uuid-main">
    <view class="tool-title">GUID 生成器</view>

    <!-- 版本选择 -->
    <view class="input-group">
      <text class="label">版本:</text>
	  <radio-group @change="selectVersion"> 
      <view class="option-group">
        <label class="radio-label" v-for="v in versionOptions" :key="v.value">
          <radio :value="v.value"  color="#5d2e8b"  :checked="version === v.value" />
		  
          <text>{{ v.label }}</text>
        </label>
      </view>
	  </radio-group>
    </view>

    <!-- v5 命名空间 -->
    <view class="input-group" v-if="version === 'v5'">
      <text class="label">命名空间:</text>
      <input
        v-model="namespace"
        placeholder="DNS / URL / 或 UUID"
        class="cyber-input"
        @blur="validateNamespace"
      />
    </view>

    <!-- v5 名称 -->
    <view class="input-group" v-if="version === 'v5'">
      <text class="label">名称:</text>
      <input
        v-model="name"
        placeholder="例如: example.com"
        class="cyber-input"
      />
    </view>

    <!-- 数量：滑块 + 输入框（垂直排列） -->
    <view class="input-group">
      <text class="label">数量:</text>
      <view class="slider-vertical-container">
        <!-- 滑块 -->
        <slider
          :value="count"
          @change="handleSliderChange"
          min="1"
          max="1000"
          step="1"
		  block-size="16"
          show-value
         activeColor="#5a5a8a"
         backgroundColor="#3a3a4a"
        />
        <!-- 输入框（窄宽度） -->
        <input
          type="number"
          v-model="count"
          class="cyber-input"
          @input="handleInputChange"
          @blur="handleInputBlur"
        />
      </view>
    </view>

    <!-- 大小写 -->
    <view class="input-group">
      <text class="label">大小:</text>
	  <radio-group @change="caseTypeFunction"> 
      <view class="option-group">
        <label class="radio-label" v-for="opt in caseOptions" :key="opt.value">
          <radio :value="opt.value"  color="#5d2e8b" :checked="caseType === opt.value" />
          <text>{{ opt.label }}</text>
        </label>
      </view>
	  </radio-group>
    </view>

    <!-- 括号 -->
    <view class="input-group">
      <text class="label">格式:</text>
	  <radio-group @change="bracesFunction"> 
      <view class="option-group">
        <label class="radio-label" v-for="opt in braceOptions" :key="opt.value">
          <radio :value="opt.value"  color="#5d2e8b" :checked="braces === opt.value" />
          <text>{{ opt.label }}</text>
        </label>
      </view>
	  </radio-group>
    </view>

    <!-- 操作按钮 -->
    <view class="button-group responsive-buttons">
      <button @click="generateGUID" class="cyber-button">生成</button>
      <button @click="copyAll" class="cyber-button">复制全部</button>
      <button @click="exportToFile" class="cyber-button">导出</button>
    </view>

    <!-- 结果展示 -->
    <view class="result-container">
      <scroll-view scroll-y class="scroll-wrapper" v-if="guidList.length > 0">
        <view class="result-item" v-for="(guid, index) in guidList" :key="index">
          <text class="index">{{ index + 1 }}.</text>
          <text class="uuid-text">{{ guid }}</text>
          <button @click="copySingle(guid)" class="copy-btn">复制</button>
        </view>
      </scroll-view>
      <view class="empty-placeholder" v-else>
        <text>点击“生成”开始</text>
      </view>
    </view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      count: 1,
      version: 'v4',
      caseType: 'upper',
      braces: 'with',
      namespace: '6ba7b810-9dad-11d1-80b4-00c04fd430c8', // DNS
      name: 'example.com',
      guidList: [],
      versionOptions: [
        { label: 'v1', value: 'v1' },
        { label: 'v4', value: 'v4' },
        { label: 'v5', value: 'v5' }
      ],
      caseOptions: [
        { label: '大写', value: 'upper' },
        { label: '小写', value: 'lower' }
      ],
      braceOptions: [
        { label: '带 {}', value: 'with' },
        { label: '不带', value: 'without' }
      ]
    };
  },
  methods: {
    selectVersion(evt) {
		
	  for (let i = 0; i < this.versionOptions.length; i++) {
		 if (this.versionOptions[i].value === evt.detail.value) {
			 this.version = this.versionOptions[i].value;
			 break;
		 }
	  }
      if (this.version === 'v5' && !this.namespace) {
        this.namespace = '6ba7b810-9dad-11d1-80b4-00c04fd430c8';
        this.name = 'example.com';
      }
    },
	caseTypeFunction(evt){
		for (let i = 0; i < this.caseOptions.length; i++) {
			 if (this.caseOptions[i].value === evt.detail.value) {
				 this.caseType = this.caseOptions[i].value;
				 break;
			 }
		}
	},
	bracesFunction(evt){
		for (let i = 0; i < this.braceOptions.length; i++) {
			 if (this.braceOptions[i].value === evt.detail.value) {
				 this.braces = this.braceOptions[i].value;
				 break;
			 }
		}
	},
	
	
    handleSliderChange(e) {
      this.count = Number(e.detail.value);
    },
    handleInputChange(e) {
      let value = Number(e.detail.value.trim());
      if (isNaN(value)) value = 1;
      this.count = Math.max(1, Math.min(1000, value));
    },
    handleInputBlur(e) {
      let value = Number(e.detail.value.trim());
      if (isNaN(value)) value = 1;
      value = Math.max(1, Math.min(1000, value));
      if (value !== this.count) this.count = value;
    },
    validateNamespace() {
      if (!this.namespace.trim()) {
        this.namespace = '6ba7b810-9dad-11d1-80b4-00c04fd430c8';
      }
    },

    // 手动生成 v1 UUID（基于时间）
    generateV1() {
      const now = new Date().getTime();
      const time = now + new Date().getTimezoneOffset() * 60000;
      const hex = time.toString(16);
      return [
        hex.slice(-8),
        hex.slice(-12, -8),
        '1' + hex.slice(-13, -12) + '0',
        ((Math.random() * 0x3fff) | 0x8000).toString(16),
        (Math.random() * 0xffffffffffff | 0).toString(16).padStart(12, '0')
      ].join('-');
    },

    // 手动生成 v5 UUID（SHA-1 哈希）
    generateV5(name, namespace) {
      const utf8 = unescape(encodeURIComponent(name));
      const bytes = [];
      for (let i = 0; i < utf8.length; i++) {
        bytes.push(utf8.charCodeAt(i));
      }
      const input = namespace.replace(/-/g, '') + bytes.join('');
      const hash = this.sha1(input);
      const h = hash.substr(0, 32);
      return [
        h.substr(0, 8),
        h.substr(8, 4),
        '5' + h.substr(13, 3),
        ((parseInt(h[16], 16) & 0x3) | 0x8).toString(16) + h.substr(17, 3),
        h.substr(20, 12)
      ].join('-');
    },

    // 简易 SHA-1 实现（仅用于演示，生产建议用 crypto.subtle）
    sha1(str) {
      function rotateLeft(n, s) {
        return (n << s) | (n >>> (32 - s));
      }
      let bytes = [];
      for (let i = 0; i < str.length; i++) {
        bytes.push(str.charCodeAt(i));
      }
      bytes.push(0x80);
      const l = bytes.length / 4 + 2;
      const N = Math.ceil(l / 16);
      const M = new Array(N);
      for (let i = 0; i < N; i++) {
        M[i] = new Array(16);
        for (let j = 0; j < 16; j++) {
          M[i][j] =
            bytes[i * 64 + j * 4] << 24 |
            bytes[i * 64 + j * 4 + 1] << 16 |
            bytes[i * 64 + j * 4 + 2] << 8 |
            bytes[i * 64 + j * 4 + 3];
        }
      }
      M[N - 1][14] = (bytes.length - 1) * 8;
      let H = [0x67452301, 0xefcdab89, 0x98badcfe, 0x10325476, 0xc3d2e1f0];
      for (let i = 0; i < N; i++) {
        let W = new Array(80);
        for (let t = 0; t < 16; t++) W[t] = M[i][t];
        for (let t = 16; t < 80; t++) {
          W[t] = rotateLeft(W[t - 3] ^ W[t - 8] ^ W[t - 14] ^ W[t - 16], 1);
        }
        let a = H[0], b = H[1], c = H[2], d = H[3], e = H[4];
        for (let t = 0; t < 80; t++) {
          let s = Math.floor(t / 20);
          let K = [0x5a827999, 0x6ed9eba1, 0x8f1bbcdc, 0xca62c1d6][s];
          let temp = (rotateLeft(a, 5) + [
            (b & c) | (~b & d),
            b ^ c ^ d,
            (b & c) | (b & d) | (c & d),
            b ^ c ^ d
          ][s] + e + W[t] + K) & 0xffffffff;
          e = d; d = c; c = rotateLeft(b, 30); b = a; a = temp;
        }
        H[0] = (H[0] + a) & 0xffffffff;
        H[1] = (H[1] + b) & 0xffffffff;
        H[2] = (H[2] + c) & 0xffffffff;
        H[3] = (H[3] + d) & 0xffffffff;
        H[4] = (H[4] + e) & 0xffffffff;
      }
      return H.map(v => ('00000000' + v.toString(16)).slice(-8)).join('');
    },

    formatGUID(guid) {
      let result = this.caseType === 'upper' ? guid.toUpperCase() : guid.toLowerCase();
      return this.braces === 'with' ? `{${result}}` : result;
    },

    generateGUID() {
      if (this.count < 1 || this.count > 1000) {
        uni.showToast({ title: '数量1-1000', icon: 'none' });
        return;
      }
      this.guidList = [];
      for (let i = 0; i < this.count; i++) {
        let guid = '';
        switch (this.version) {
          case 'v1':
            guid = this.generateV1();
            break;
          case 'v4':
            guid = 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, c => {
              const r = Math.random() * 16 | 0;
              const v = c === 'x' ? r : (r & 0x3 | 0x8);
              return v.toString(16);
            });
            break;
          case 'v5':
            if (!this.name) {
              uni.showToast({ title: '请输入名称', icon: 'none' });
              return;
            }
            let ns = this.namespace.trim();
            if (ns === 'DNS') ns = '6ba7b810-9dad-11d1-80b4-00c04fd430c8';
            else if (ns === 'URL') ns = '6ba7b811-9dad-11d1-80b4-00c04fd430c8';
            try {
              guid = this.generateV5(this.name, ns);
            } catch (e) {
              uni.showToast({ title: '命名空间错误', icon: 'none' });
              return;
            }
            break;
        }
        this.guidList.push(this.formatGUID(guid));
      }
    },

    copySingle(guid) {
      uni.setClipboardData({
        data: guid,
        success: () => uni.showToast({ title: '已复制', icon: 'success' })
      });
    },

    copyAll() {
      if (!this.guidList.length) {
        uni.showToast({ title: '无内容', icon: 'none' });
        return;
      }
      const all = this.guidList.join('\n');
      uni.setClipboardData({
        data: all,
        success: () => uni.showToast({ title: `复制${this.guidList.length}个`, icon: 'success' })
      });
    },

    exportToFile() {
      if (!this.guidList.length) {
        uni.showToast({ title: '无内容导出', icon: 'none' });
        return;
      }
      const content = this.guidList.join('\n');
      const blob = new Blob([content], { type: 'text/plain;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `GUID_${this.version}_${Date.now()}.txt`;
      a.click();
      URL.revokeObjectURL(url);
      uni.showToast({ title: '已导出', icon: 'success' });
    }
  }
};
</script>

<style lang="scss" scoped>
$primary-bg: rgba(20, 20, 30, 0.9);
$secondary-bg: rgba(30, 30, 40, 0.8);
$border-color: #3a3a4a;
$text-light: #e0e0ff;
$text-gray: #a0a0c0;
$accent-color: #a7a7f9;

.uuid-main {
  padding: 16px;
  border: 1px solid $border-color;
  border-radius: 8px;
  background: $primary-bg;
  display: flex;
  flex-direction: column;
  gap: 12px;
  font-size: 14px;
  color: $text-light;
  max-width: 100%;
  margin: 0 auto;
  box-sizing: border-box;

  @media (min-width: 768px) {
    font-size: 16px;
    padding: 24px;
    gap: 16px;
  }
}

.tool-title {
  text-align: center;
  color: $text-light;
  font-size: 1.3em;
  font-weight: 600;
  margin-bottom: 12px;
}

.input-group {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
  margin-bottom: 8px;

  .label {
    color: $text-gray;
    font-size: 0.9em;
    min-width: 50px;
    text-align: right;
  }

  .cyber-input {
    flex: 1;
    min-width: 120px;
    padding: 8px 10px;
    background: $secondary-bg;
    color: $text-light;
    border: 1px solid #4a4a6a;
    border-radius: 4px;
    font-size: 0.95em;

    &::placeholder {
      color: #7a7a9a;
    }
  }

  .slider-vertical-container {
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

  .custom-slider {
    width: 100%;
    height: 24px;

    &::-webkit-slider-runnable-track {
      background: linear-gradient(90deg, #5a5a8a 0%, #7b7bcd 50%, #5a5a8a 100%);
      height: 8px;
      border-radius: 4px;
      box-shadow: 0 1px 3px rgba(0, 0, 0, 0.3);
      border: 1px solid #4a4a6a;
    }

    &::-webkit-slider-thumb {
      appearance: none;
      height: 18px;
      width: 18px;
      border-radius: 50%;
      background: #55557f;
      border: 2px solid #464668;
      box-shadow: 0 2px 6px rgba(77, 77, 115, 0.5);
      cursor: pointer;
      margin-top: -5px;
      transition: transform 0.1s ease, box-shadow 0.2s ease;

      &:hover {
        transform: scale(1.15);
        box-shadow: 0 0 10px rgba(77, 77, 115, 0.5);
      }
    }
  }

  .slider-input {
    width: 100%;
    max-width: 100px;
    text-align: center;
    padding: 6px 8px;
    font-size: 0.9em;
    background: rgba(30, 30, 50, 0.8);
    color: #fff;
    border: 1px solid #5a5a8a;
    border-radius: 4px;
    outline: none;

    &::placeholder {
      color: #7a7a9a;
    }

    &:focus {
      border-color: #55557f;
      box-shadow: 0 0 0 2px rgba(77, 77, 115, 0.5);
    }
  }

  .option-group {
    display: flex;
    gap: 15px;
    flex: 1;
    flex-wrap: wrap;
  }

  .radio-label {
    display: flex;
    align-items: center;
    gap: 4px;
    font-size: 0.9em;
    color: #c0c0e0;

    radio {
      transform: scale(0.7);
    }
  }
}

.button-group {
  display: flex;
  gap: 10px;
  margin: 12px 0;

  &.responsive-buttons {
    @media (max-width: 480px) {
      flex-direction: column;
    }
  }

  .cyber-button {
    flex: 1;
    background: rgba(40, 40, 60, 0.8);
    color: $text-light;
    border: 1px solid #4a4a6a;
    padding: 10px 16px;
    border-radius: 4px;
    font-size: 0.95em;
    transition: background 0.2s;

    &:active {
      background: rgba(60, 60, 80, 0.8);
    }
  }
}

.result-container {
  border: 1px solid $border-color;
  border-radius: 6px;
  background: $secondary-bg;
  flex: 1;
  min-height: 200px;
  display: flex;
  flex-direction: column;
}

.scroll-wrapper {
  flex: 1;
  padding: 6px;
}

.empty-placeholder {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  color: $text-gray;
  font-size: 0.9em;
}

.result-item {
  display: flex;
  align-items: center;
  padding: 8px 10px;
  border-bottom: 1px solid $border-color;
  font-family: 'Courier New', monospace;
  font-size: 0.9em;
  word-break: break-all;

  &:last-child {
    border-bottom: none;
  }

  .index {
    color: $text-gray;
    width: 24px;
    font-size: 0.85em;
    flex-shrink: 0;
  }

  .uuid-text {
    flex: 1;
    color: $accent-color;
    padding: 0 8px;
    letter-spacing: 0.5px;
  }

  .copy-btn {
    background: rgba(81, 81, 121, 0.8);
    color: #fff;
    border: 1px solid #7878b3;
    padding: 4px 8px;
    border-radius: 3px;
    font-size: 0.85em;

    &:active {
      background: rgba(116, 116, 173, 0.8);
    }
  }
}

@media (max-width: 360px) {
  .uuid-main {
    padding: 12px;
    font-size: 13px;
  }
  .cyber-button {
    padding: 8px;
    font-size: 0.9em;
  }
}
</style>