<template>
  <div class="sip-sequence-diagram">
    <h3>SIP 信令时序图</h3>
    <p><strong>Call-ID:</strong> {{ iccCallId }}</p>

    <div class="diagram-container">
      <!-- 端点及其生命线 -->
      <div class="endpoints-with-lifelines">
        <div
            v-for="ep in endpoints"
            :key="ep"
            :ref="el => setEndpointRef(el, ep)"
            class="endpoint-container"
        >
          <div class="endpoint-label">{{ ep }}</div>
          <div class="lifeline"></div>
        </div>
      </div>

      <!-- 时序主体 -->
      <div class="sequence-area">


        <div
            v-for="msg in connections"
            :key="msg.id + '_' + forceRerender"
            class="message-item"
            :style="{ top: getMessageTop(msg) }"
        >
          <!-- 整体容器：负责线段 + 标签 -->
          <div
              class="message-container"
              :class="getArrowDirection(msg)"
              :style="getArrowPosition(msg)"
          >
            <!-- 标签：在线段正上方，居中，可上下偏移 -->
            <div
                class="arrow-label-above"
                @click="() => showContent(msg)"
                @click.stop
            >
              {{ formatLabel(msg) }}
            </div>
            <!-- 箭头线段 -->
            <div class="arrow-segment">
              <div class="message-connector">
                <div class="arrow-line">
                  <div class="arrow-head"></div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
  <div
      v-if="showModal"
      class="modal-overlay"
      @click="closeModal"
  >
    <!-- 模态框内容 -->
    <div class="modal-content" @click.stop>
      <h4>SIP 消息详情</h4>
      <pre class="sip-content">{{ modalContent }}</pre>
      <button @click="closeModal" class="modal-close-btn">关闭</button>
    </div>
  </div>
</template>

<script setup lang="ts">
import {computed, ref, nextTick, onMounted} from 'vue';

const showModal = ref(false);
const modalContent = ref('');

// 存储端点 DOM 元素引用
const endpointRefs = ref<Record<string, HTMLElement>>({});
const forceRerender = ref(0);
// 设置 ref
const setEndpointRef = (el: HTMLElement | null, ep: string) => {
  if (el) {
    endpointRefs.value[ep] = el;
  }
};

// 组件挂载完成后，强制重新渲染一次，确保 endpointRefs 已建立
onMounted(async () => {
  await nextTick(); // 等待 DOM 完全渲染
  forceRerender.value = 1; // 触发一次重新渲染
});

// 格式化标签并绑定点击事件
const showContent = (msg: SipMessage) => {
  modalContent.value = msg.content || 'No content available.';
  showModal.value = true;
};

// 关闭模态框
const closeModal = () => {
  showModal.value = false;
};

// 支持按 ESC 关闭（可选）
window.addEventListener('keydown', (e) => {
  if (e.key === 'Escape') {
    closeModal();
  }
});

interface SipMessage {
  id: number;
  time: string;
  from: string;
  content: string;
  to: string;
  type: string;
  iccCallId?: string;
  sipCallId?: string;
}

const props = defineProps<{
  messages: SipMessage[];
}>();

// 按照时间排序
const messages = computed(() => {
  return [...props.messages].sort((a, b) => {
    return a.time.localeCompare(b.time);
  });
});



const iccCallId = computed(() => messages.value[0]?.iccCallId || 'Unknown');

const getMessageTop = (msg: SipMessage): string => {
  const index = connections.value.findIndex(m => m.id === msg.id);

  const BASE_TOP = 10;     // 第一条消息距离顶部 10px
  const STEP_PX = 40;      // 每条消息间隔 40px

  return `${BASE_TOP + index * STEP_PX}px`;
};


const endpoints = computed(() => {
  const orderedEndpoints = [] as string[];
  const seenEndpoints = new Set<string>();

  messages.value.forEach(msg => {
    // 处理 from
    if (msg.from && msg.from.trim() !== '') {
      const from = msg.from.trim();
      if (!seenEndpoints.has(from)) {
        orderedEndpoints.push(from);
        seenEndpoints.add(from);
      }
    }

    // 处理 to
    if (msg.to && msg.to.trim() !== '') {
      const to = msg.to.trim();
      if (!seenEndpoints.has(to)) {
        orderedEndpoints.push(to);
        seenEndpoints.add(to);
      }
    }
  });

  return orderedEndpoints;
});


const connections = computed(() => {
  return messages.value.filter(msg => msg.from && msg.to);
});

const formatMethod = (type: string): string => {
  const map: Record<string, string> = {
    INVITE: 'INVITE',
    ACK: 'ACK',
    BYE: 'BYE',
    '100': '100 Trying',
    '180': '180 Ringing',
    '183': '183 Session Progress',
    '200': '200 OK',
  };
  return map[type] || type;
};


// 提取时间中的 HH:mm:ss.SSS 格式（只保留毫秒）
const formatTime = (isoTime: string): string => {
  const date = new Date(isoTime);
  const hours = String(date.getUTCHours()).padStart(2, '0');
  const minutes = String(date.getMinutes()).padStart(2, '0');
  const seconds = String(date.getSeconds()).padStart(2, '0');
  const ms = String(date.getMilliseconds()).padStart(3, '0');
  return `${hours}:${minutes}:${seconds}.${ms}`;
};

// 生成最终显示标签：例如 "INVITE 16:30:45.123"
const formatLabel = (msg: SipMessage): string => {
  const method = formatMethod(msg.type);
  return `${method} ${formatTime(msg.time)}`;
};

const getArrowDirection = (msg: SipMessage) => {
  const fromIndex = endpoints.value.indexOf(msg.from?.trim());
  const toIndex = endpoints.value.indexOf(msg.to?.trim());

  // 如果 from 或 to 不在有效端点列表中（比如 null、未识别），返回居中
  if (fromIndex === -1 || toIndex === -1) {
    return 'center';
  }

  if (fromIndex < toIndex) {
    return 'left-to-right';
  } else if (fromIndex > toIndex) {
    return 'right-to-left';
  } else {
    return 'center'; // 同一个端点（如 self-message）
  }
};


// 获取两个端点之间的连接线样式（真实像素位置）
const getArrowPosition = (msg: SipMessage) => {
  const fromEp = msg.from?.trim();
  const toEp = msg.to?.trim();

  if (!fromEp || !toEp) {
    return { left: '50%', width: '0' };
  }

  const fromEl = endpointRefs.value[fromEp];
  const toEl = endpointRefs.value[toEp];

  if (!fromEl || !toEl) {
    // 元素未渲染，返回空样式（后续会重渲染）
    return { left: '50%', width: '0' };
  }

  // 获取两个元素的中心点
  const fromRect = fromEl.getBoundingClientRect();
  const toRect = toEl.getBoundingClientRect();

  const containerRect = document.querySelector('.diagram-container')?.getBoundingClientRect();
  if (!containerRect) return { left: '50%', width: '0' };

  const fromCenter = fromRect.left - containerRect.left + fromRect.width / 2;
  const toCenter = toRect.left - containerRect.left + toRect.width / 2;

  const left = Math.min(fromCenter, toCenter);
  const width = Math.abs(toCenter - fromCenter);

  return {
    left: `${left}px`,
    width: `${width}px`,
    height: '2px', // 确保线高度正确
  };
};
</script>

<style scoped>
.sip-sequence-diagram {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  padding: 20px;
  border: 1px solid #ddd;
  border-radius: 12px;
  background-color: #f8f9fa;
}

h3 {
  text-align: center;
  color: #2c3e50;
}

p {
  text-align: center;
  color: #666;
  margin-bottom: 20px;
}

.diagram-container {
  position: relative;
}

.endpoints-with-lifelines {
  display: flex;
  justify-content: space-between;
  margin-bottom: 20px;
  position: relative;
  z-index: 1;
}

.endpoint-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  min-width: 120px;
}

.endpoints {
  display: flex;
  justify-content:  space-between;
  margin-bottom: 40px;
  font-weight: bold;
  font-size: 14px;
}

.endpoint-label {
  padding: 8px 12px;
  border-radius: 6px;
  color: white;
  background-color: #6c5ce7;
  min-width: 120px;
  text-align: center;
}

.endpoint-label.local {
  background-color: #0984e3;
}

.sequence-area {
  position: absolute;
  top: 50px;
  left: 0;
  width: 100%;
  min-height: 300px;
}

.lifelines {
  position: absolute;
  top: 0;
  bottom: 0;
  width: 100%;
  display: flex;
  justify-content:  space-between;
  z-index: 1;
}

.lifeline {
  width: 2px;
  height: calc(100vh - 200px);
  background: repeating-linear-gradient(
      to bottom,
      #333 0px,
      #333 2px,
      transparent 2px,
      transparent 6px
  );
  margin-top: 5px;
  z-index: 2;
}
.message-arrows {
  position: relative;
  z-index: 3;
  margin-top: 10px;
}

.message-item {
  position: absolute;
  left: 0;
  width: 100%;
}

.message-container {
  position: absolute;
  height: 50px; /* 与 message-item 一致 */
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  z-index: 3;
}

.arrow-segment {
  position: relative;
  width: 100%;
  height: 20px;
  display: flex;
  align-items: center;
  transform: translateX(0);
}

.message-connector {
  width: 100%;
  height: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
}

.arrow-line {
  height: 2px;
  background: #000;
  width: 100%;
  position: relative;
}

.arrow-head {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  width: 0;
  height: 0;
}

.left-to-right .arrow-head {
  right: 0;
  border-left: 6px solid #000;
  border-top: 4px solid transparent;
  border-bottom: 4px solid transparent;
}

.right-to-left .arrow-head {
  left: 0;
  border-right: 6px solid #000;
  border-top: 4px solid transparent;
  border-bottom: 4px solid transparent;
}

/* 标签样式 */
.arrow-label-above {
  position: relative;
  top: 0;
  font-size: 13px;
  font-weight: 600;
  color: #2d3436;
  background: white;
  padding: 2px 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
  white-space: nowrap;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.2);
  z-index: 4;
  font-family: monospace;
  cursor: pointer;
}

/* 模态框遮罩 */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

/* 模态框主体 */
.modal-content {
  background: white;
  border-radius: 10px;
  padding: 20px;
  width: 80%;
  max-width: 800px;
  max-height: 80vh;
  overflow-y: auto;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
  position: relative;
}

.modal-content h4 {
  margin-top: 0;
  color: #333;
  border-bottom: 1px solid #eee;
  padding-bottom: 10px;
}

/* SIP 内容显示区域 */
.sip-content {
  font-family: 'Courier New', monospace;
  font-size: 13px;
  line-height: 1.5;
  color: #1a1a1a;
  white-space: pre-wrap;
  word-wrap: break-word;
  background: #f5f5f5;
  padding: 15px;
  border-radius: 6px;
  max-height: 500px;
  overflow-y: auto;
  margin: 15px 0;
}

/* 关闭按钮 */
.modal-close-btn {
  background-color: #6c5ce7;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
}

.modal-close-btn:hover {
  background-color: #5a4fcf;
}
</style>