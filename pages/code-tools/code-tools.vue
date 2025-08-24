<template>
  <view class="code-main">
	  <view class="formatter-container">
	    <view class="header">
	      <!-- <text class="title">数据格式化工具</text> -->
	      <text class="subtitle">支持 MD5, URL, Unicode, ASCII, Base64, SHA等编码加解密转换</text>
	    </view>
	  
	    <view class="main-layout">
	      <!-- 输入区域 -->
	      <view class="panel input-panel">
	        <view class="panel-header">
	          <text class="panel-title">输入</text>
	        </view>
	        <textarea
	          class="data-textarea panel-content"
	  		  maxlength="-1"
	          v-model="inputText"
	          :rows="inputRows"
	          placeholder="请输入内容..."
	        />
	      </view>
	  
	      <!-- 操作按钮区域 -->
	      <view class="operations-panel">
	        <view class="operations-grid">
	          <button
	            v-for="(op, index) in operations"
	            :key="op.label"
	            class="operation-button"
	            :class="{ active: currentOpIndex === index }"
	            @click="executeOperation(index)"
	          >
	            {{ op.label }}
	          </button>
	        </view>
	      </view>
	  
	      <!-- 输出区域 -->
	      <view class="panel output-panel">
	        <view class="panel-header">
	          <text class="panel-title">输出</text>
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
	  </view>
  </view>	
 
</template>

<script>
// import CryptoJS from '../../common/crypto-js.min.js'

export default {
  name: 'CodeTools',
  data() {
    return {
      inputText: '',
      outputText: '',
      currentOpIndex: -1,
      outputStatus: {
        message: '',
        type: '' // 'success' or 'error'
      },
      operations: [
        { label: 'MD5 加密', action: 'md5Encode' },
		{ label: 'URL Encode', action: 'urlEncode' },
		{ label: 'URL Decode', action: 'urlDecode' },
		
		{ label: '中文 → Unicode', action: 'chineseToUnicode' },
		{ label: 'Unicode → 中文', action: 'unicodeToChinese'},
		
		{ label: '中文 → ASCII', action: 'chineseToAscii' },
		{ label: 'ASCII → 中文', action: 'asciiToChinese' },
		
		{ label: 'Base64 编码', action: 'base64Encode' },
		{ label: 'Base64 解码', action: 'base64Decode' },
		
		{ label: 'Unicode → ASCII', action: 'unicodeToAscii' },
		{ label: 'ASCII → Unicode', action: 'asciiToUnicode' },
		{ label: 'SHA1 加密', action: 'sha1Encode' },
		{ label: 'SHA256 加密', action: 'sha256Encode' },
		{ label: 'SHA512 加密', action: 'sha512Encode' },

		{ label: 'Escape 编码', action: 'escapeEncode' },
		{ label: 'Escape 解码', action: 'escapeDecode' },
		
		{ label: '摩尔斯电码 加密', action: 'morseEncode' },
		{ label: '摩尔斯电码 解密', action: 'morseDecode' },
		
      ]
    }
  },
  computed: {
    inputRows() {
      const lines = this.inputText.split('\n').length;
      return Math.min(Math.max(lines, 5), 20);
    },
    outputRows() {
      const lines = this.outputText.split('\n').length;
      return Math.min(Math.max(lines, 5), 20);
    }
  },
  methods: {
    showStatus(message, type) {
      this.outputStatus = { message, type };
      clearTimeout(this.statusTimeout);
      this.statusTimeout = setTimeout(() => {
        this.outputStatus = { message: '', type: '' };
      }, 3000);
    },

    // --- JSON 相关 ---
    formatJSON() {
      try {
        const parsed = JSON.parse(this.inputText);
        this.outputText = JSON.stringify(parsed, null, 2);
        this.showStatus('JSON 格式化成功', 'success');
      } catch (error) {
        this.showStatus(`JSON 错误: ${error.message}`, 'error');
      }
    },
	// --- Base64 ---
	base64Encode() {
		try {
			// btoa 处理 Unicode 字符可能有问题，先用 encodeURIComponent 和 unescape 转换
			const encoded = btoa(unescape(encodeURIComponent(this.inputText)));
			this.outputText = encoded;
			this.showStatus('Base64 编码成功', 'success');
		} catch (error) {
			this.showStatus(`Base64 编码错误: ${error.message}`, 'error');
		}
	},

	base64Decode() {
		try {
			// atob 解码后用 escape 和 decodeURIComponent 转换回 Unicode
			const decoded = decodeURIComponent(escape(atob(this.inputText)));
			this.outputText = decoded;
			this.showStatus('Base64 解码成功', 'success');
		} catch (error) {
			this.showStatus(`Base64 解码错误: 输入可能无效`, 'error');
		}
	},

	// --- Escape ---
	escapeEncode() {
		try {
			const encoded = escape(this.inputText);
			this.outputText = encoded;
			this.showStatus('Escape 编码成功', 'success');
		} catch (error) {
			this.showStatus(`Escape 编码错误: ${error.message}`, 'error');
		}
	},

	escapeDecode() {
		try {
			const decoded = unescape(this.inputText);
			this.outputText = decoded;
			this.showStatus('Escape 解码成功', 'success');
		} catch (error) {
			this.showStatus(`Escape 解码错误: ${error.message}`, 'error');
		}
	},

	// --- MD5/SHA1/SHA256/SHA512 (使用 CryptoJS) ---
	md5Encode() {
		try {
			const hash = CryptoJS.MD5(this.inputText).toString();
			this.outputText = hash;
			this.showStatus('MD5 加密成功', 'success');
		} catch (error) {
			this.showStatus(`MD5 加密错误: ${error.message}`, 'error');
		}
	},

	sha1Encode() {
		try {
			const hash = CryptoJS.SHA1(this.inputText).toString();
			this.outputText = hash;
			this.showStatus('SHA1 加密成功', 'success');
		} catch (error) {
			this.showStatus(`SHA1 加密错误: ${error.message}`, 'error');
		}
	},

	sha256Encode() {
		try {
			const hash = CryptoJS.SHA256(this.inputText).toString();
			this.outputText = hash;
			this.showStatus('SHA256 加密成功', 'success');
		} catch (error) {
			this.showStatus(`SHA256 加密错误: ${error.message}`, 'error');
		}
	},

	sha512Encode() {
		try {
			const hash = CryptoJS.SHA512(this.inputText).toString();
			this.outputText = hash;
			this.showStatus('SHA512 加密成功', 'success');
		} catch (error) {
			this.showStatus(`SHA512 加密错误: ${error.message}`, 'error');
		}
	},

	// --- 摩尔斯电码 ---
	morseEncode() {
		 const morseCodeMap = {
			'A': '.-', 'B': '-...', 'C': '-.-.', 'D': '-..', 'E': '.', 'F': '..-.', 'G': '--.', 'H': '....',
			'I': '..', 'J': '.---', 'K': '-.-', 'L': '.-..', 'M': '--', 'N': '-.', 'O': '---', 'P': '.--.',
			'Q': '--.-', 'R': '.-.', 'S': '...', 'T': '-', 'U': '..-', 'V': '...-', 'W': '.--', 'X': '-..-',
			'Y': '-.--', 'Z': '--..',
			'0': '-----', '1': '.----', '2': '..---', '3': '...--', '4': '....-', '5': '.....',
			'6': '-....', '7': '--...', '8': '---..', '9': '----.',
			'.': '.-.-.-', ',': '--..--', '?': '..--..', "'": '.----.', '!': '-.-.--',
			'/': '-..-.', '(': '-.--.', ')': '-.--.-', '&': '.-...', ':': '---...', ';': '-.-.-.',
			'=': '-...-', '+': '.-.-.', '-': '-....-', '_': '..--.-', '"': '.-..-.', '$': '...-..-',
			'@': '.--.-.', ' ': '/'
		};

		try {
			let result = '';
			const upperText = this.inputText.toUpperCase();
			for (let i = 0; i < upperText.length; i++) {
				const char = upperText[i];
				if (morseCodeMap[char] !== undefined) {
					result += morseCodeMap[char] + ' ';
				} else {
					// 如果字符不在映射表中，可以选择忽略或报错
					result += '? '; // 用 ? 表示未知字符
				}
			}
			this.outputText = result.trim();
			this.showStatus('摩尔斯电码加密成功', 'success');
		} catch (error) {
			this.showStatus(`摩尔斯电码加密错误: ${error.message}`, 'error');
		}
	},

	morseDecode() {
		const morseCodeMap = {
			'.-': 'A', '-...': 'B', '-.-.': 'C', '-..': 'D', '.': 'E', '..-.': 'F', '--.': 'G', '....': 'H',
			'..': 'I', '.---': 'J', '-.-': 'K', '.-..': 'L', '--': 'M', '-.': 'N', '---': 'O', '.--.': 'P',
			'--.-': 'Q', '.-.': 'R', '...': 'S', '-': 'T', '..-': 'U', '...-': 'V', '.--': 'W', '-..-': 'X',
			'-.--': 'Y', '--..': 'Z',
			'-----': '0', '.----': '1', '..---': '2', '...--': '3', '....-': '4', '.....': '5',
			'-....': '6', '--...': '7', '---..': '8', '----.': '9',
			'.-.-.-': '.', '--..--': ',', '..--..': '?', '.----.': "'", '-.-.--': '!',
			'-..-.': '/', '-.--.': '(', '-.--.-': ')', '.-...': '&', '---...': ':', '-.-.-.': ';',
			'-...-': '=', '.-.-.': '+', '-....-': '-', '..--.-': '_', '.-..-.': '"', '...-..-': '$',
			'.--.-.': '@', '/': ' '
		};

		try {
			let result = '';
			const codes = this.inputText.split(' ');
			for (let i = 0; i < codes.length; i++) {
				const code = codes[i].trim();
				if (code === '') continue; // 跳过空字符串
				if (morseCodeMap[code] !== undefined) {
					result += morseCodeMap[code];
				} else {
					// 如果摩尔斯码不在映射表中
					result += '?'; // 用 ? 表示未知码
				}
			}
			this.outputText = result;
			this.showStatus('摩尔斯电码解密成功', 'success');
		} catch (error) {
			this.showStatus(`摩尔斯电码解密错误: ${error.message}`, 'error');
		}
	},

	 // --- ASCII/Unicode/中文互转 ---
	asciiToUnicode() {
		try {
			let result = '';
			for (let i = 0; i < this.inputText.length; i++) {
				const code = this.inputText.charCodeAt(i);
				result += '\\u' + ('0000' + code.toString(16)).slice(-4);
			}
			this.outputText = result;
			this.showStatus('ASCII 转 Unicode 成功', 'success');
		} catch (error) {
			this.showStatus(`ASCII 转 Unicode 错误: ${error.message}`, 'error');
		}
	},

	unicodeToAscii() {
		try {
			// 将 \uXXXX 形式的 Unicode 转回 ASCII/字符
			this.outputText = this.inputText.replace(/\\u[\dA-F]{4}/gi, function (match) {
				return String.fromCharCode(parseInt(match.replace(/\\u/g, ''), 16));
			});
			this.showStatus('Unicode 转 ASCII 成功', 'success');
		} catch (error) {
			this.showStatus(`Unicode 转 ASCII 错误: ${error.message}`, 'error');
		}
	},

	unicodeToChinese() {
		try {
			// 假设输入是 \uXXXX 形式的 Unicode
			this.outputText = this.inputText.replace(/\\u[\dA-F]{4}/gi, function (match) {
				return String.fromCharCode(parseInt(match.replace(/\\u/g, ''), 16));
			});
			this.showStatus('Unicode 转中文成功', 'success');
		} catch (error) {
			this.showStatus(`Unicode 转中文错误: ${error.message}`, 'error');
		}
	},

	chineseToUnicode() {
		try {
			// 将所有字符（包括中文）转为 \uXXXX 形式
			let result = '';
			for (let i = 0; i < this.inputText.length; i++) {
				const code = this.inputText.charCodeAt(i);
				result += '\\u' + ('0000' + code.toString(16)).slice(-4);
			}
			this.outputText = result;
			this.showStatus('中文转 Unicode 成功', 'success');
		} catch (error) {
			this.showStatus(`中文转 Unicode 错误: ${error.message}`, 'error');
		}
	},

	asciiToChinese() {
		// ASCII 转中文在 JS 中通常就是 Unicode 转中文，因为 ASCII 是 Unicode 的子集
		// 假设输入是包含 ASCII 和 \uXXXX 的混合字符串
		try {
			this.unicodeToChinese(); // 复用 Unicode 转中文逻辑
			// 如果只是纯 ASCII 数字，需要特殊处理，这里简化为调用 Unicode 转换
			this.showStatus('ASCII 转中文处理完成 (视输入而定)', 'info');
		} catch (error) {
			this.showStatus(`ASCII 转中文错误: ${error.message}`, 'error');
		}
	},

	chineseToAscii() {
		// 中文转 ASCII 通常指转为 Unicode (\uXXXX) 形式
		try {
			this.chineseToUnicode(); // 复用中文转 Unicode 逻辑
			this.showStatus('中文转 ASCII 处理完成 (转为 Unicode 形式)', 'info');
		} catch (error) {
			this.showStatus(`中文转 ASCII 错误: ${error.message}`, 'error');
		}
	},

	// --- URL 编码/解码 ---
	urlEncode() {
		try {
			const encoded = encodeURIComponent(this.inputText);
			this.outputText = encoded;
			this.showStatus('URL Encode 成功', 'success');
		} catch (error) {
			this.showStatus(`URL Encode 错误: ${error.message}`, 'error');
		}
	},

	urlDecode() {
		try {
			const decoded = decodeURIComponent(this.inputText);
			this.outputText = decoded;
			this.showStatus('URL Decode 成功', 'success');
		} catch (error) {
			this.showStatus(`URL Decode 错误: ${error.message}`, 'error');
		}
	},

	
	
    executeOperation(index) {
      this.currentOpIndex = index;
      const action = this.operations[index].action;
      this[action]();
    }
  }
}
</script>

<style scoped>
.code-main {
	background-color: #0A0A0F;
	border-radius: 10px;
	margin: 0 10px 0px 10px; /* 模拟 20rpx */
	/* 关键：自身可滚动，替代 scroll-view */
	overflow-y: auto;
	/* 可选：自定义滚动条样式 (如果平台支持) */
	scrollbar-width: thin;
	scrollbar-color: #4a4a8a #1a1a2e;
	 z-index: 100;
}	
/* 赛博朋克霓虹主题 */
.formatter-container {
  display: flex;
  flex-direction: column;
  height: calc(100vh - 80px); /* ✅ 关键：减去顶部栏高度 */
  background-color: #0A0A0F; /* 深邃的黑色背景 */
  border-radius: 10px;
  color: #E0E0FF; /* 主要文字颜色，浅紫色 */
  font-family: 'Orbitron', 'Roboto Mono', monospace; /* 科技感字体 */
  overflow: hidden;
  z-index: 100;
}

.header {
  padding: 15px 20px;
  background: rgba(10, 10, 15, 0.8); /* 半透明背景 */
  color: #ffffff;
  text-align: center;
  flex-shrink: 0;
  border-bottom: 1px solid #1a1a2e;
  box-shadow: 0 2px 10px rgba(0, 255, 255, 0.1); /* 霓虹蓝微光 */
  position: relative;
  overflow: hidden;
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

.title {
  font-size: 28px;
  font-weight: 700;
  display: block;
  margin-bottom: 8px;
  text-shadow: 0 0 5px #00FFFF, 0 0 10px #00FFFF; /* 霓虹蓝发光 */
  letter-spacing: 1px;
}

.subtitle {
  font-size: 14px;
  opacity: 0.8;
  display: block;
  color: #a0a0ff;
  text-shadow: 0 0 2px #a0a0ff; /* 微弱发光 */
}

.main-layout {
  display: grid;
  grid-template-columns: 1fr 220px 1fr;
  flex: 1;
  overflow: hidden;
  gap: 0;
  min-height: 0;
  padding: 15px;
  box-sizing: border-box;
}

.panel {
  display: flex;
  flex-direction: column;
  overflow: hidden;
  background-color: rgba(20, 20, 35, 0.85); /* 深色半透明面板 */
  border-radius: 10px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.5);
  border: 1px solid rgba(100, 100, 150, 0.1);
  position: relative;
  overflow: hidden;
}

.panel::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 2px;
  background: linear-gradient(90deg, #00FFFF, #FF00FF); /* 蓝紫渐变顶部光 */
}

.input-panel {
  margin-right: 7px;
}

.output-panel {
  margin-left: 7px;
}

.panel-header {
  padding: 16px 20px;
  border-bottom: 1px solid #2a2a4a;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-shrink: 0;
  background-color: rgba(30, 30, 50, 0.7);
}

.panel-title {
  font-size: 17px;
  font-weight: 600;
  color: #d0d0ff;
  text-shadow: 0 0 2px #d0d0ff;
}

.panel-content {
  flex: 1;
  border: 1px solid #3a3a5a;
  border-radius: 0 0 10px 10px;
  box-shadow: inset 0 2px 8px rgba(0, 0, 0, 0.4);
  padding: 12px;
  box-sizing: border-box;
  overflow: auto;
  background-color: #0f0f1a; /* 更深的输入背景 */
  color: #d4d4ff;
  font-family: inherit;
  font-size: 14px;
  line-height: 1.6;
}

.data-textarea {
  width: 100%;
  height: 100%;
  border: none;
  resize: none;
  font-family: inherit;
  font-size: inherit;
  line-height: inherit;
  background-color: transparent;
  color: inherit;
  outline: none;
  box-sizing: border-box;
}

.output-textarea {
  background-color: #121225; /* 输出区背景稍有不同 */
  color: #a0e0ff; /* 输出文字偏蓝 */
}
  .operations-panel {
    display: flex;
    align-items: flex-start;
    justify-content: center;
    background: rgba(25, 25, 45, 0.7);
    padding: 15px 5px;
	/* height: 700rpx; */
    overflow-y: auto;
    scrollbar-width: thin;
    scrollbar-color: #4a4a8a #1a1a2e;
    border-radius: 10px;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
    margin: 0 7px;
	
    max-width: 300px; /* 限制面板最大宽度以演示效果 */
  }

  .operations-panel::-webkit-scrollbar {
    width: 8px;
  }

  .operations-panel::-webkit-scrollbar-track {
    background: #1a1a2e;
    border-radius: 4px;
  }

  .operations-panel::-webkit-scrollbar-thumb {
    background-color: #4a4a8a;
    border-radius: 4px;
  }

  /* 核心优化：使用 Grid 布局实现两列等宽 */
  .operations-grid {
    display: grid;
    /* 关键：创建两列，每列宽度相等 */
    grid-template-columns: repeat(1, 1fr);
    /* 设置行间距和列间距 */
    gap: 12px;
    width: 100%; /* 占满父容器 */
  }

  .operation-button {
    /* 让按钮填满其 Grid 单元格 */
    width: 100%;
    padding: 8px 6px; /* 稍微增加上下内边距 */
    background: linear-gradient(135deg, #1a1a2e, #2a2a4a);
    border: 1px solid #3a3a5a;
    border-radius: 6px;
    cursor: pointer;
    font-size: 11px;
    font-weight: 800;
    color: #ffffff;
    transition: all 0.25s cubic-bezier(0.25, 0.8, 0.25, 1);
    /* 文本居中 */
    text-align: center;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
    /* flex-shrink: 0; Grid 布局下不需要 */
    position: relative;
    overflow: hidden;
    letter-spacing: 0.5px;
    /* 确保内边距不影响宽度计算 */
    box-sizing: border-box;
  }

  .operation-button::before {
    content: '';
    position: absolute;
    top: 0;
    left: -100%;
    width: 100%;
    height: 100%;
    background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.1), transparent);
    transition: 0.5s;
  }

  .operation-button:hover::before {
    left: 100%;
  }

  .operation-button:hover {
    background: linear-gradient(135deg, #2a2a4a, #3a3a5a);
    border-color: #5a5aaa;
    color: #ffffff;
    transform: translateY(-2px);
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.3), 0 0 8px rgba(100, 100, 255, 0.2);
  }

  .operation-button.active {
    background: linear-gradient(135deg, #00FFFF, #0088ff);
    color: #000;
    border-color: #00FFFF;
    box-shadow: 0 0 15px rgba(0, 255, 255, 0.5), 0 0 5px rgba(0, 255, 255, 0.5) inset;
    font-weight: 600;
    text-shadow: none;
  }
.status-message {
  font-size: 13px;
  padding: 5px 12px;
  border-radius: 20px;
  font-weight: 500;
  animation: popIn 0.3s ease-out;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
  border: 1px solid;
}
@keyframes popIn {
  0% { transform: scale(0.8); opacity: 0; }
  70% { transform: scale(1.05); }
  100% { transform: scale(1); opacity: 1; }
}

.status-message.success {
  background: rgba(0, 40, 40, 0.8); /* 深蓝绿色背景 */
  color: #aaffee; /* 浅蓝绿色文字 */
  border-color: #00aaff66; /* 半透明蓝边框 */
  text-shadow: 0 0 3px #aaffee;
  box-shadow: 0 0 8px rgba(0, 200, 255, 0.3);
}

.status-message.error {
  background: rgba(40, 0, 40, 0.8); /* 深紫红色背景 */
  color: #ffaaee; /* 浅紫红色文字 */
  border-color: #ff00aa66; /* 半透明紫红边框 */
  text-shadow: 0 0 3px #ffaaee;
  box-shadow: 0 0 8px rgba(255, 0, 170, 0.3);
}

@media (max-width: 900px) {
  .main-layout {
    grid-template-columns: 1fr;
    grid-template-rows: 1fr auto 1fr;
    grid-template-areas: 
      "input"
      "buttons"
      "output";
    padding: 10px;
  }

  .input-panel { grid-area: input; margin: 0 0 10px 0; border-right: none; border-bottom: 1px solid #2a2a4a; }
  .operations-panel { grid-area: buttons; padding: 15px; margin: 0; }
  .output-panel { grid-area: output; margin: 10px 0 0 0; border-left: none; border-top: 1px solid #2a2a4a; }

  .operations-grid {
    flex-direction: row;
    flex-wrap: wrap;
    justify-content: center;
  }
  
  .operation-button {
    font-size: 12px;
    padding: 10px 8px;
    flex: 1 1 auto;
    min-width: calc(50% - 6px);
  }
}

@media (max-width: 600px) {
  .title {
    font-size: 24px;
  }
  
  .subtitle {
    font-size: 12px;
  }
  
  .panel-header {
    padding: 12px 15px;
  }
  
  .panel-title {
    font-size: 15px;
  }
  
  .data-textarea {
    font-size: 12px;
  }
  
  .panel-content {
      padding: 10px;
  }
  
  .operation-button {
    min-width: calc(50% - 6px);
    padding: 8px 6px;
    font-size: 11px;
  }
}
</style>



