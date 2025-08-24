<template>
	<view class="json-main" style="background-color: black;">
		<view class="formatter-container">
		  <view class="header">
		    <!-- <text class="title">数据格式化工具</text> -->
		    <text class="subtitle">支持 JSON, XML, YAML 的格式化、压缩与相互转换</text>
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
		        placeholder="请输入 JSON、XML 或 YAML 字符串..."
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
import jsyaml from '../../node_modules/js-yaml'

export default {
  name: 'JsonTools',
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
        { label: 'JSON格式校验', action: 'formatJSON' },
		{ label: 'JSON去转义', action: 'unescapeJson' },
		{ label: 'JSON转义', action: 'escapeJson' },
        { label: 'JSON压缩', action: 'minifyJSON' },
		// { label: '转为 JSON', action: 'convertToJSON' },
		{ label: 'JSON转YAML', action: 'convertToYAML' },
		{ label: 'JSON转XML', action: 'convertToXML' }, // 新增按钮
		{ label: 'JSON转GET参数', action: 'jsonToQuery' },
		{ label: 'XML转JSON', action: 'xmlToJsonSuper' },
        { label: 'XML格式化', action: 'formatXML' },
        { label: 'XML压缩', action: 'minifyXML' },
		{ label: 'YAML转JSON', action: 'yamlToJsonSuper' },
        { label: 'YAML格式化', action: 'formatYAML' }
        
        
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
    minifyJSON() {
      try {
        const parsed = JSON.parse(this.inputText);
        this.outputText = JSON.stringify(parsed);
        this.showStatus('JSON 压缩成功', 'success');
      } catch (error) {
        this.showStatus(`JSON 错误: ${error.message}`, 'error');
      }
    },
	unescapeJson() {
		const input = this.inputText.trim();
		if (!input) {
			this.setOutputStatus('error', '输入不能为空');
			return '请输入内容';
		}
		try {
			// 更健壮的去转义实现
			const unescape = (str) => {
				return str.replace(/\\(u[0-9a-fA-F]{4}|[^u])/, (match, grp) => {
					if (grp.startsWith('u')) {
						return String.fromCharCode(parseInt(grp.slice(1), 16));
					}
					const escapes = {
						'"': '"',
						'\\': '\\',
						'/': '/',
						'b': '\b',
						'f': '\f',
						'n': '\n',
						'r': '\r',
						't': '\t'
					};
					return escapes[grp] || grp;
				});
			};

			let unescapedStr = input;
			let prevStr;
			// 循环去转义直到字符串不再变化，防止多重转义
			do {
				prevStr = unescapedStr;
				unescapedStr = unescape(unescapedStr);
			} while (unescapedStr !== prevStr);

			// 验证结果是否为有效JSON
			JSON.parse(unescapedStr);
			this.showStatus( 'JSON去转义成功','success');
			// return unescapedStr;
			this.outputText = unescapedStr;
		} catch (e) {
			this.showStatus( `去转义失败或结果非有效JSON: ${e.message}`,'error');
			// return `错误: ${e.message}`;
		}
	},
	escapeJson() {
		const input = this.inputText.trim();
		if (!input) {
			this.showStatus( '输入不能为空','error');
			// return '请输入内容';
		}
		try {
			// 尝试解析为JSON对象，如果成功则序列化两次再裁剪，实现转义
			const jsonObj = JSON.parse(input);
			const escapedStr = JSON.stringify(JSON.stringify(jsonObj));
			const result = escapedStr.slice(1, -1);
			this.showStatus( 'JSON对象转义成功','success');
			this.outputText = result;
			// return result;
		} catch (e) {
			// 如果不是有效JSON对象，则将其整体作为字符串进行转义
			const escapedStr = JSON.stringify(input);
			const result = escapedStr.slice(1, -1);
			this.showStatus( '输入已作为字符串转义','success');
			this.outputText = result;
			// return result;
		}
	},
	jsonToQuery() {
		const input = this.inputText.trim();
		if (!input) {
			this.showStatus( '输入不能为空','error');
			// return '请输入内容';
		}
		try {
			const jsonObj = JSON.parse(input);
			if (typeof jsonObj !== 'object' || jsonObj === null || Array.isArray(jsonObj)) {
				this.showStatus( '输入必须是JSON对象','error');
				// return '错误: 输入必须是JSON对象';
			}
			const params = new URLSearchParams();
			for (const key in jsonObj) {
				if (jsonObj.hasOwnProperty(key)) {
					// 简单处理数组，用逗号连接
					const value = Array.isArray(jsonObj[key]) ? jsonObj[key].join(',') : jsonObj[key];
					params.append(key, value);
				}
			}
			const result = params.toString();
			this.showStatus( 'JSON转GET参数成功','success');
			this.outputText = result;
			// return result;
		} catch (e) {
			this.showStatus( `转换失败: ${e.message}`,'error');
			this.outputText = result;
			// return `错误: ${e.message}`;
		}
	},
    // --- XML 相关 ---
    xmlToJsonSuper(){
		const input = this.inputText.trim();
		if (!input) {
			this.showStatus( '输入不能为空','error');
			// return '请输入内容';
		}
		this.convertToJSON();
	},
	yamlToJsonSuper(){
		const input = this.inputText.trim();
		if (!input) {
			this.showStatus( '输入不能为空','error');
			// return '请输入内容';
		}
		this.convertToJSON();
	},
    formatXML() {
      try {
        const parser = new DOMParser();
        const xmlDoc = parser.parseFromString(this.inputText, "text/xml");

        if (xmlDoc.getElementsByTagName('parsererror').length > 0) {
          throw new Error('XML 解析失败');
        }

        const formatted = this.formatXmlString(this.inputText);
        this.outputText = formatted;
        this.showStatus('XML 格式化成功', 'success');
      } catch (error) {
        this.showStatus(`XML 错误: ${error.message}`, 'error');
      }
    },
    minifyXML() {
      try {
        const parser = new DOMParser();
        const xmlDoc = parser.parseFromString(this.inputText, "text/xml");

        if (xmlDoc.getElementsByTagName('parsererror').length > 0) {
          throw new Error('XML 解析失败');
        }

        const minified = this.inputText.replace(/>\s+</g, '><').trim();
        this.outputText = minified;
        this.showStatus('XML 压缩成功', 'success');
      } catch (error) {
        this.showStatus(`XML 错误: ${error.message}`, 'error');
      }
    },
    formatXmlString(xml) {
      let formatted = '';
      let indent = '';
      const tab = '  ';

      xml.split(/>\s*</).forEach(node => {
        if (node.match(/^\/\w/)) {
          indent = indent.substring(tab.length);
        }
        formatted += indent + '<' + node + '>\r\n';
        if (node.match(/^<?\w[^>]*[^\/]$/)) {
          indent += tab;
        }
      });

      return formatted.substring(1, formatted.length - 3);
    },

    // --- YAML 相关 ---
    formatYAML() {
      try {
        const parsed = jsyaml.load(this.inputText);
        const formatted = jsyaml.dump(parsed, {
          indent: 2,
          lineWidth: -1
        });
        this.outputText = formatted;
        this.showStatus('YAML 格式化成功', 'success');
      } catch (error) {
        this.showStatus(`YAML 错误: ${error.message}`, 'error');
      }
    },

    // --- 转换器 ---
    convertToJSON() {
      const input = this.inputText.trim();

      if (input.startsWith('{') || input.startsWith('[')) {
        try {
          JSON.parse(input);
          this.outputText = input;
          this.showStatus('已是 JSON', 'success');
        } catch {
          this.showStatus('JSON 格式错误', 'error');
        }
      } else if (input.startsWith('<')) {
        try {
          const parser = new DOMParser();
          const xmlDoc = parser.parseFromString(input, "text/xml");

          if (xmlDoc.getElementsByTagName('parsererror').length > 0) {
            throw new Error('XML 解析失败');
          }

          const json = this.xmlToJson(xmlDoc);
          this.outputText = JSON.stringify(json, null, 2);
          this.showStatus('XML 转 JSON 成功', 'success');
        } catch (error) {
          this.showStatus(`XML 转换失败: ${error.message}`, 'error');
        }
      } else {
        try {
          const parsed = jsyaml.load(input);
          this.outputText = JSON.stringify(parsed, null, 2);
          this.showStatus('YAML 转 JSON 成功', 'success');
        } catch (error) {
          this.showStatus(`转换失败`, 'error');
        }
      }
    },
    convertToYAML() {
      const input = this.inputText.trim();

      if (input.startsWith('{') || input.startsWith('[')) {
        try {
          const parsed = JSON.parse(input);
          const yaml = jsyaml.dump(parsed, { indent: 2, lineWidth: -1 });
          this.outputText = yaml;
          this.showStatus('JSON 转 YAML 成功', 'success');
        } catch (error) {
          this.showStatus(`JSON 转换失败: ${error.message}`, 'error');
        }
      } else if (input.startsWith('<')) {
        try {
          const parser = new DOMParser();
          const xmlDoc = parser.parseFromString(input, "text/xml");

          if (xmlDoc.getElementsByTagName('parsererror').length > 0) {
            throw new Error('XML 解析失败');
          }

          const json = this.xmlToJson(xmlDoc);
          const yaml = jsyaml.dump(json, { indent: 2, lineWidth: -1 });
          this.outputText = yaml;
          this.showStatus('XML 转 YAML 成功', 'success');
        } catch (error) {
          this.showStatus(`XML 转换失败: ${error.message}`, 'error');
        }
      } else {
        try {
          jsyaml.load(input);
          this.outputText = input;
          this.showStatus('已是 YAML', 'success');
        } catch {
          this.showStatus('YAML 格式错误', 'error');
        }
      }
    },
    // --- 新增功能: JSON 转 XML ---
    convertToXML() {
      const input = this.inputText.trim();
      if (!(input.startsWith('{') || input.startsWith('['))) {
        this.showStatus('输入不是有效的 JSON', 'error');
        return;
      }

      try {
        const jsonObj = JSON.parse(input);
        const xmlDoc = this.jsonToXml(jsonObj);
        const serializer = new XMLSerializer();
        let xmlString = serializer.serializeToString(xmlDoc);

        // 格式化输出的 XML
        xmlString = this.formatXmlString(xmlString);
        this.outputText = xmlString;
        this.showStatus('JSON 转 XML 成功', 'success');
      } catch (error) {
        console.error("JSON to XML Error:", error); // 保留日志以便调试
        this.showStatus(`JSON 转 XML 失败: ${error.message}`, 'error');
      }
    },

    // --- 辅助函数 ---
    xmlToJson(xml) {
      let obj = {};

      if (xml.nodeType == 1) {
        if (xml.attributes.length > 0) {
          obj["@attributes"] = {};
          for (let j = 0; j < xml.attributes.length; j++) {
            const attribute = xml.attributes.item(j);
            obj["@attributes"][attribute.nodeName] = attribute.nodeValue;
          }
        }
      } else if (xml.nodeType == 3) {
        obj = xml.nodeValue.trim();
      }

      if (xml.hasChildNodes()) {
        for (let i = 0; i < xml.childNodes.length; i++) {
          const item = xml.childNodes.item(i);
          const nodeName = item.nodeName;

          if (typeof (obj[nodeName]) == "undefined") {
            obj[nodeName] = this.xmlToJson(item);
          } else {
            if (typeof (obj[nodeName].push) == "undefined") {
              const old = obj[nodeName];
              obj[nodeName] = [];
              obj[nodeName].push(old);
            }
            obj[nodeName].push(this.xmlToJson(item));
          }
        }
      }

      if (Object.keys(obj).length === 1 && obj["#text"] !== undefined) {
        return obj["#text"];
      }

      return obj;
    },
    // 新增辅助函数: JSON 转 XML
    jsonToXml(obj, doc = null, rootName = "root") {
       // 如果是第一次调用，创建文档
       const isRootCall = doc === null;
       if (isRootCall) {
           doc = document.implementation.createDocument(null, rootName, null);
       }

       const root = isRootCall ? doc.documentElement : doc;

       const appendData = (parentElement, key, value) => {
           if (value === null || value === undefined) {
               // 对于 null/undefined，创建一个空元素
               const elem = doc.createElement(key);
               parentElement.appendChild(elem);
           } else if (typeof value === 'object' && !Array.isArray(value)) {
               // 对象: 递归处理
               const elem = doc.createElement(key);
               // 处理 @attributes
               if (value['@attributes']) {
                   Object.keys(value['@attributes']).forEach(attrKey => {
                       elem.setAttribute(attrKey, value['@attributes'][attrKey]);
                   });
                   // 删除 @attributes 属性，避免递归处理
                   const { '@attributes': _, ...rest } = value;
                   value = rest;
               }
               parentElement.appendChild(elem);
               this.jsonToXml(value, elem, key, doc); // 递归
           } else if (Array.isArray(value)) {
               // 数组: 为每个元素创建同名标签
               value.forEach(item => {
                   appendData(parentElement, key, item);
               });
           } else {
               // 基本类型: 创建文本节点
               const elem = doc.createElement(key);
               elem.textContent = String(value);
               parentElement.appendChild(elem);
           }
       };

       // 如果传入的是一个数组（作为根节点的子元素）
       if (Array.isArray(obj)) {
           obj.forEach((item, index) => {
                // 数组项如果是对象，使用其键名；否则使用 'item' 作为标签名
                const itemName = typeof item === 'object' && item !== null && !Array.isArray(item) ? Object.keys(item)[0] || 'item' : 'item';
                appendData(root, itemName, item);
           });
       } else {
           // 遍历对象的键值对
           for (const key in obj) {
               if (obj.hasOwnProperty(key)) {
                   appendData(root, key, obj[key]);
               }
           }
       }

       return doc;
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
.json-main{
	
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
    font-size: 10px;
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



