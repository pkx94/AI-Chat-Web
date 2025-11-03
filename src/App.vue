<template>
  <n-config-provider :theme="darkTheme" style="height:100vh">
    <n-layout has-sider style="height:100%">
      <!-- 左侧会话列表 -->
      <n-layout-sider bordered width="240" style="background-color: #f5f5f7;">
        <div style="padding:16px;">
          <n-button type="primary" block dashed @click="newSession">
            <template #icon><n-icon><add-outline /></n-icon></template>
            新会话
          </n-button>
        </div>
        <n-menu :options="menuOptions" v-model:value="sessionId" />
      </n-layout-sider>

      <!-- 主聊天区 -->
      <n-layout>
        <n-layout-header bordered style="padding:0 24px;line-height:56px;">
          <n-gradient-text size="20" gradient="linear-gradient(90deg, #667eea 0%, #764ba2 100%)">
            AI 聊天室
          </n-gradient-text>
          <n-tag round style="float:right;margin-top:16px">
            会话 {{ sessionId }}
          </n-tag>
        </n-layout-header>

        <n-layout-content ref="scrollRef" style="padding:24px;height:calc(100vh - 56px - 76px);overflow:auto">
          <!-- 消息区 -->
          <div v-for="(m, idx) in messages" :key="idx" style="margin: 12px 0;">
            <div :style="{
              display: 'flex', alignItems: 'flex-start',
              flexDirection: m.role === 'user' ? 'row-reverse' : 'row'
            }">
              <!-- 头像 -->
              <n-avatar :src="m.role === 'user' ? userAvatar : aiAvatar" :fallback-src="m.role === 'user' ? userAvatar : aiAvatar"
                round size="36" style="margin: 0 8px; flex-shrink:0;" />

              <!-- 气泡 -->
              <div :style="bubbleInnerStyle(m.role)">
                <div style="font-size:12px;opacity:.7;margin-bottom:4px">{{ time(m.ts) }}</div>
                <div style="white-space:pre-wrap;">{{ m.content }}</div>
              </div>
            </div>
          </div>

          <!-- 正在输入指示器（也加头像） -->
          <div v-if="answering" style="display:flex; align-items:flex-start; margin:12px 0;">
            <n-avatar :src="aiAvatar" round size="36" style="margin:0 8px;" />
            <div :style="bubbleInnerStyle('assistant')">
              <n-spin size="small" /> 正在思考...
            </div>
          </div>
        </n-layout-content>

        <!-- 底部输入区 -->
        <n-layout-footer bordered style="padding:12px 24px;display:flex;align-items:center">
          <n-input v-model:value="input" type="textarea" :autosize="{ minRows: 1, maxRows: 4 }"
            placeholder="Shift + Enter 换行，Enter 发送" style="flex:1;margin-right:12px"
            @keydown.enter.prevent="handleEnter" />
          <n-button type="primary" circle :loading="answering" @click="send">
            <template #icon><n-icon><send-outline /></n-icon></template>
          </n-button>
        </n-layout-footer>
      </n-layout>
    </n-layout>
  </n-config-provider>
</template>

<script setup>
import { ref, nextTick, computed } from 'vue'
import { useMessage } from 'naive-ui'          // ← 去掉 darkTheme
import { SendOutline, AddOutline } from '@vicons/ionicons5'
import axios from 'axios'

const userAvatar = '🤷‍♂️'   // 也可换 https://xxx.com/user.png
const aiAvatar = '🤖'

/* 白色主题（默认 false） */
const isDark = ref(false)
const currentTheme = computed(() => (isDark.value ? darkTheme : undefined))

/* ---------- 状态 ---------- */
const sessionId = ref('1001')
const input = ref('')
const answering = ref(false)
const messages = ref([])           // {role:'user'|'assistant', content:'', ts:Date}
const scrollRef = ref(null)

/* ---------- 样式函数 ---------- */
const bubbleStyle = role => ({
  display: 'flex',
  justifyContent: role === 'user' ? 'flex-end' : 'flex-start',
  marginBottom: '12px'
})

const bubbleInnerStyle = role => ({
  maxWidth: '60%',
  padding: '10px 14px',
  borderRadius: role === 'user' ? '14px 4px 14px 14px' : '4px 14px 14px 14px',
  backgroundColor: role === 'user' ? '#409eff' : '#f1f1f1',
  color: role === 'user' ? '#fff' : '#000'
})

/* ---------- 工具 ---------- */
const scrollToBottom = async () => {
  await nextTick()
  scrollRef.value?.scrollTo({ position: 'bottom', behavior: 'smooth' })
}

const time = ts => new Date(ts).toLocaleTimeString()

/* ---------- 会话菜单 ---------- */
const menuOptions = computed(() =>
  ['1001', '1002', '1003'].map(id => ({
    label: id,
    key: id
  }))
)

const newSession = () => {
  sessionId.value = Date.now().toString()
  messages.value = []
}

/* ---------- 发送 ---------- */
const handleEnter = (e) => {
  if (!e.shiftKey) { send(); e.preventDefault() }
}

async function send() {
  if (!input.value.trim() || answering.value) return
  const userMsg = input.value.trim()
  input.value = ''
  messages.value.push({ role: 'user', content: userMsg, ts: Date.now() })
  scrollToBottom()

  answering.value = true
  const assistantMsg = { role: 'assistant', content: '', ts: Date.now() }
  messages.value.push(assistantMsg)

  try {
    const res = await fetch('/chat/stream/multi', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ sessionId: sessionId.value, message: userMsg })
    })
    const reader = res.body.getReader()
    const decoder = new TextDecoder()
    let done = false
    while (!done) {
      const { value, done: readerDone } = await reader.read()
      done = readerDone
      const raw = decoder.decode(value, { stream: true })
      // ① 去掉 SSE 前缀   ② 把换行变成空格 → 句子连续
      const chunk = raw
        .replace(/^data:\s?/gm, '')          // 去 SSE 头
        .replace(/\n/g, ' ')                 // 先连成一行
        .replace(/([。！？\.!?])\s*/g, '$1\n') // 句末标点后面留一个换行
        .trim()

      if (chunk) {
        assistantMsg.content += chunk
        scrollToBottom()
      }
    }
  } catch (e) {
    assistantMsg.content = '【网络错误】' + e
  } finally {
    answering.value = false
  }
}
</script>

<style scoped>
/* 让整页占满屏幕 */
html,
body,
#app {
  height: 100%;
  margin: 0;
}
</style>