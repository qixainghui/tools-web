<!-- components/daily-star-marquee/daily-star-marquee.vue -->
<template>
	<view class="marquee-container" :class="{ 'container-glow': glow }" :style="{ height: height + 'px' }">
		<!-- 固定标题 "每日星语" -->
		<view class="title-section">
			<text class="title-text">每日星语</text>
		</view>

		<!-- 带呼吸效果的分隔线 -->
		<view v-if="glow" class="separator-glow"></view>

		<!-- 滚动消息区域 -->
		<view class="marquee-wrapper" :class="{ 'wrapper-glow': glow }">
			<view class="marquee-viewport">
				<view
					class="marquee-content"
					:style="{
						fontSize: fontSize + 'px',
						animationDuration: animationDuration,
						animationPlayState: paused ? 'paused' : 'running'
					}"
				>
					<!-- 渲染所有消息 - 第一份 -->
					<view v-for="(msg, index) in messages" :key="'msg-original-' + index" class="marquee-message">
						<rich-text :nodes="msg" class="rich-text-content" />
					</view>
					<!-- 渲染所有消息 - 第二份 (克隆) -->
					<view v-for="(msg, index) in messages" :key="'msg-clone-' + index" class="marquee-message">
						<rich-text :nodes="msg" class="rich-text-content" />
					</view>
				</view>
			</view>
		</view>
	</view>
</template>

<script>
	export default {
		name: 'DailyStarMarquee',
		props: {
			messages: {
				type: Array,
				required: true,
				validator: (val) => Array.isArray(val) && val.length > 0 // 必须非空
			},
			duration: {
				type: Number,
				default: 15000 // 默认总时长15秒
			},
			paused: {
				type: Boolean,
				default: false
			},
			height: {
				type: Number,
				default: 50,
				validator: (val) => val > 0 && val <= 50
			},
			fontSize: {
				type: Number,
				default: 14
			},
			glow: {
				type: Boolean,
				default: true
			}
		},
		data() {
			return {};
		},
		computed: {
			animationDuration() {
				// 动画时长是单次滚动所需时间的两倍，因为内容被复制了
				return (this.duration * 2) / 1000 + 's'; 
			}
		},
		methods: {
			// handleClick 可根据需要添加
			// handleClick() {
			// 	this.$emit('click');
			// }
		}
	};
</script>

<style scoped>
	.marquee-container {
		/* 宽度自适应父容器 */
		width: 100%; 
		display: flex;
		align-items: center;
		/* 背景与主题一致 */
		background-color: #121212; 
		box-sizing: border-box;
		border-radius: 8px;
		overflow: hidden;
		/* --- 整体容器的呼吸光效 (默认无光) --- */
		box-shadow: inset 0 0 2px rgba(0, 0, 0, 0.3);
		transition: box-shadow 0.3s ease;
	}

	.marquee-container.container-glow {
		animation: container-breath-glow 6s ease-in-out infinite alternate;
	}

	@keyframes container-breath-glow {
		from {
			box-shadow: inset 0 0 2px rgba(0, 0, 0, 0.3), 0 0 2px rgba(0, 122, 255, 0.05);
		}
		to {
			box-shadow: inset 0 0 2px rgba(0, 0, 0, 0.3), 0 0 4px rgba(0, 122, 255, 0.15), 0 0 8px rgba(0, 122, 255, 0.08);
		}
	}
	/* ------------------------------------- */


	.title-section {
		flex-shrink: 0;
		height: 100%;
		display: flex;
		align-items: center;
		justify-content: center;
		padding: 0 15px;
		background-color: #121212;
		border-top-left-radius: 8px;
		border-bottom-left-radius: 8px;
		/* 标题文字的呼吸光效 */
		animation: title-breath-glow 4s ease-in-out infinite alternate;
	}

	/* 标题文字的呼吸光效 */
	@keyframes title-breath-glow {
		from {
			text-shadow: 0 0 2px rgba(192, 192, 192, 0.2), 0 0 1px rgba(192, 192, 192, 0.1);
		}
		to {
			text-shadow: 0 0 4px rgba(192, 192, 192, 0.4), 0 0 8px rgba(192, 192, 192, 0.2);
		}
	}

	.title-text {
		font-size: 14px;
		font-weight: 500;
		color: #dadcfd; 
		letter-spacing: 0.5px;
		/* text-shadow: 0 0 2px #59c9ff, 0 0 1px #8adafd; */
	}

	/* --- 新增：带呼吸效果的分隔线 --- */
	.separator-glow {
		flex-shrink: 0;
		width: 1px;
		height: 60%; /* 分隔线高度略小于容器 */
		align-self: center; /* 垂直居中 */
		background: rgba(100, 100, 100, 0.3); /* 默认的细线颜色 */
		box-shadow: 0 0 1px rgba(100, 100, 100, 0.2);
		animation: separator-breath-glow 5s ease-in-out infinite alternate;
		border-radius: 1px; /* 给分隔线一点圆角 */
	}

	@keyframes separator-breath-glow {
		from {
			background: rgba(100, 100, 100, 0.3);
			box-shadow: 0 0 1px rgba(100, 100, 100, 0.2);
		}
		to {
			background: rgba(150, 150, 150, 0.5); /* 稍亮一点 */
			box-shadow: 0 0 2px rgba(100, 150, 255, 0.3), 0 0 4px rgba(100, 150, 255, 0.1);
		}
	}
	/* ------------------------------ */


	.marquee-wrapper {
		flex-grow: 1;
		height: 100%;
		background-color: #121212; 
		box-shadow: inset 0 0 4px rgba(0, 0, 0, 0.5);
		border-top-right-radius: 8px;
		border-bottom-right-radius: 8px;
		box-sizing: border-box;
		overflow: hidden;
		transition: box-shadow 0.3s ease; 
	}

	.marquee-wrapper.wrapper-glow {
		animation: wrapper-breath-glow 4s ease-in-out infinite alternate;
	}

	/* 滚动区域的呼吸光效 */
	@keyframes wrapper-breath-glow {
		from {
			box-shadow: inset 0 0 4px rgba(0, 0, 0, 0.5), 0 0 2px rgba(0, 122, 255, 0.1);
		}
		to {
			box-shadow: inset 0 0 4px rgba(0, 0, 0, 0.5), 0 0 6px rgba(0, 122, 255, 0.3), 0 0 12px rgba(0, 122, 255, 0.15);
		}
	}

	.marquee-viewport {
		position: relative;
		width: 100%;
		height: 100%;
		overflow: hidden;
	}

	.marquee-content {
		position: absolute;
		top: 0;
		left: 0;
		height: 100%;
		display: flex;
		align-items: center;
		white-space: nowrap;
		transform: translateX(0); 
		animation: marquee-scroll v-bind(animationDuration) linear infinite;
		animation-play-state: running;
	}

	/* 定义无缝循环的关键帧 */
	@keyframes marquee-scroll {
		0% {
			transform: translateX(0);
		}
		100% {
			transform: translateX(-50%);
		}
	}

	.marquee-message {
		margin-right: 60px;
		white-space: nowrap;
	}

	.rich-text-content {
		display: inline-block;
		line-height: inherit;
		color: #E0E0E0;
		font-size: inherit;
	}

	.rich-text-content strong {
		color: #4DA1FF;
		font-weight: 600;
	}

	.rich-text-content em,
	.rich-text-content i {
		color: #FFB84D;
		font-style: italic;
	}

	.rich-text-content span {
		line-height: inherit;
		color: inherit;
	}
</style>



