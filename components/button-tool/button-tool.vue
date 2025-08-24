<template>
  <view class="nav-container-b">
    <button
      v-for="(item, index) in items"
      :key="index"
      @click="handleSelect(index)"
      :class="['nav-button', { active: selectedIndex === index }]"
      :style="getButtonStyle(index)"
    >
      <text :style="getTextStyle()">{{ item.title }}</text>
    </button>
  </view>
</template>

<script>
export default {
  name: 'ButtonTool',
  props: {
    items: {
      type: Array,
      required: true,
      default: () => []
    },
    selectedIndex: {
      type: Number,
      default: 0
    },
    containerBgColor: {
      type: String,
      default: '#121212'
    },
    buttonStyle: {
      type: Object,
      default: () => ({})
    },
    textStyle: {
      type: Object,
      default: () => ({})
    }
  },
  data() {
    return {
      baseBlue: '#1890ff',
      baseButtonStyle: {
        backgroundColor: 'rgba(255, 255, 255, 0.08)',
        color: 'rgba(255, 255, 255, 0.85)',
        border: '1px solid rgba(255, 255, 255, 0.12)',
        textAlign: 'center',
        textDecoration: 'none',
        display: 'inline-flex',
        justifyContent: 'center',
        alignItems: 'center',
        cursor: 'pointer',
        borderRadius: '6px',
        boxShadow: `0 2px 4px rgba(24, 144, 255, 0.1)`,
        transition: 'all 0.3s cubic-bezier(0.645, 0.045, 0.355, 1)',
        padding: '12px 24px', // 默认内边距
        minWidth: '80px',    // 默认最小宽度
        minHeight: '40px',   // 默认最小高度
        fontSize: '14px',
        fontWeight: '500'
      },
      activeButtonStyle: {
        backgroundColor: 'rgba(24, 144, 255, 0.2)',
        color: '#1890ff',
        borderColor: 'rgba(24, 144, 255, 0.4)',
        boxShadow: `0 0 0 2px rgba(24, 144, 255, 0.2), 0 4px 8px rgba(24, 144, 255, 0.3)`,
        transform: 'translateY(-2px)'
      }
    };
  },
  methods: {
    handleSelect(index) {
      this.$emit('select', index);
    },
    getButtonStyle(index) {
      let style = { ...this.baseButtonStyle, ...this.buttonStyle };

      if (index === this.selectedIndex) {
        style = { ...style, ...this.activeButtonStyle };
        delete style.animation;
      } else {
        style.animation = 'breathe 3s ease-in-out infinite';
      }
      
      return style;
    },
    getTextStyle() {
        return { ...this.baseButtonStyle, ...this.textStyle };
    }
  }
};
</script>

<style scoped>
.nav-container-b {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
  justify-content: center;
  background-color: v-bind(containerBgColor); 
  padding: 20px;
  box-sizing: border-box;
  width: 100%; /* 确保容器占满宽度 */
}

.nav-button-b {
  outline: none;
  /* 移除默认的 Android 按钮样式 */
  -webkit-appearance: none;
  appearance: none;
}

.nav-button-b.active {
   animation: none;
}

.nav-button-b:not(.active):hover {
  /* 基础库可能不完全支持 :hover，但保留作为增强 */
  background-color: rgba(255, 255, 255, 0.12);
  border-color: rgba(255, 255, 255, 0.2);
  box-shadow: 0 4px 8px rgba(24, 144, 255, 0.15);
}

@keyframes breathe {
  0% {
    box-shadow: 0 2px 4px rgba(24, 144, 255, 0.1), 0 0 4px rgba(24, 144, 255, 0.05);
  }
  50% {
    box-shadow: 0 2px 8px rgba(24, 144, 255, 0.2), 0 0 8px rgba(24, 144, 255, 0.1);
  }
  100% {
    box-shadow: 0 2px 4px rgba(24, 144, 255, 0.1), 0 0 4px rgba(24, 144, 255, 0.05);
  }
}
</style>




