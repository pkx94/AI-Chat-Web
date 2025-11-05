<template>
  <div class="chat-app">
    <!-- 左侧边栏 -->
    <div class="sidebar" :class="{ collapsed: sidebarCollapsed }">
      <div class="sidebar-header">
        <button class="new-chat-btn" @click="newSession">
          <n-icon :size="20" :component="AddOutline" />
          <span>新对话</span>
        </button>
      </div>
      <div class="sidebar-content">
        <div class="session-list">
          <div
            v-for="session in sessions"
            :key="session.id"
            :class="['session-item', { active: session.id === sessionId }]"
            @click="switchSession(session.id)"
          >
            <div class="session-info">
              <div class="session-title">{{ session.title || '新对话' }}</div>
              <div class="session-time">{{ formatRelativeTime(session.updatedAt) }}</div>
            </div>
            <button
              v-if="session.id === sessionId"
              class="delete-session-btn"
              @click.stop="deleteSession(session.id)"
            >
              <n-icon :size="16" :component="TrashOutline" />
            </button>
          </div>
          <div v-if="sessions.length === 0" class="empty-sessions">
            <p>还没有对话</p>
          </div>
        </div>
      </div>
    </div>

    <!-- 主内容区 -->
    <div class="main-content">
      <!-- 侧边栏收起按钮 -->
      <button class="sidebar-toggle" @click="toggleSidebar">
        <n-icon :size="20" :component="sidebarCollapsed ? ChevronForwardOutline : ChevronBackOutline" />
      </button>

      <!-- 聊天区域 -->
      <div ref="chatContainer" class="chat-container">
        <div class="messages-wrapper">
          <!-- 空状态 -->
          <div v-if="messages.length === 0 && !answering" class="empty-chat">
            <div class="empty-icon">
              <n-icon :size="64" :component="SparklesOutline" />
            </div>
            <h2>开始新的对话</h2>
            <p>问我任何问题，我会尽力帮助你</p>
          </div>

          <!-- 消息列表 -->
          <div v-for="(m, idx) in messages" :key="idx" class="message-item" :class="m.role">
            <div class="message-avatar">
              <div class="avatar-circle" :class="m.role">
                <n-icon
                  v-if="m.role === 'user'"
                  :size="20"
                  :component="PersonCircleOutline"
                  class="avatar-icon"
                />
                <n-icon
                  v-else
                  :size="20"
                  :component="SparklesOutline"
                  class="avatar-icon"
                />
              </div>
            </div>
            <div class="message-content">
              <div class="message-bubble" :class="m.role">
                <div class="message-text" v-html="formatMessage(m.content)"></div>
              </div>
              <div class="message-time">{{ formatTime(m.ts) }}</div>
            </div>
          </div>

          <!-- 正在输入 -->
          <div v-if="answering" class="message-item assistant">
            <div class="message-avatar">
              <div class="avatar-circle assistant">
                <n-icon :size="20" :component="SparklesOutline" class="avatar-icon" />
              </div>
            </div>
            <div class="message-content">
              <div class="message-bubble assistant">
                <div class="typing-indicator">
                  <span></span>
                  <span></span>
                  <span></span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- 输入区域 -->
      <div class="input-area">
        <div class="input-wrapper">
          <div class="input-box">
            <textarea
              v-model="input"
              ref="inputRef"
              class="input-textarea"
              placeholder="Ask Anything..."
              rows="1"
              @keydown="handleKeyDown"
              @input="handleInput"
            ></textarea>
            <button
              class="send-button"
              :disabled="!input.trim() || answering"
              @click="send"
            >
              <n-icon v-if="!answering" :size="20" :component="SendOutline" />
              <n-spin v-else size="small" />
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, nextTick, computed, watch, onMounted } from 'vue'
import { useMessage, useDialog } from 'naive-ui'
import {
  SendOutline,
  AddOutline,
  TrashOutline,
  PersonCircleOutline,
  SparklesOutline,
  ChevronBackOutline,
  ChevronForwardOutline
} from '@vicons/ionicons5'

const message = useMessage()
const dialog = useDialog()

/* ---------- 状态 ---------- */
const sessionId = ref(null)
const input = ref('')
const answering = ref(false)
const messages = ref([])
const sessions = ref([])
const chatContainer = ref(null)
const inputRef = ref(null)
const sidebarCollapsed = ref(false)

/* ---------- 计算属性 ---------- */
const currentSession = computed(() =>
  sessions.value.find(s => s.id === sessionId.value)
)

/* ---------- 存储键名 ---------- */
const STORAGE_KEY_SESSIONS = 'ai_chat_sessions'
const STORAGE_KEY_MESSAGES = 'ai_chat_messages'

/* ---------- 工具函数 ---------- */
const scrollToBottom = async () => {
  await nextTick()
  if (chatContainer.value) {
    chatContainer.value.scrollTop = chatContainer.value.scrollHeight
  }
}

const formatTime = (ts) => {
  const date = new Date(ts)
  const now = new Date()
  const diff = now - date
  const minutes = Math.floor(diff / 60000)

  if (minutes < 1) return '刚刚'
  if (minutes < 60) return `${minutes}分钟前`
  if (date.toDateString() === now.toDateString()) {
    return date.toLocaleTimeString('zh-CN', { hour: '2-digit', minute: '2-digit' })
  }
  return date.toLocaleDateString('zh-CN', { month: 'short', day: 'numeric' })
}

const formatRelativeTime = (ts) => {
  const date = new Date(ts)
  const now = new Date()
  const diff = now - date
  const days = Math.floor(diff / 86400000)

  if (days === 0) return '今天'
  if (days === 1) return '昨天'
  if (days < 7) return `${days}天前`
  return date.toLocaleDateString('zh-CN', { month: 'short', day: 'numeric' })
}

const formatMessage = (content) => {
  return content
    .replace(/\n/g, '<br>')
    .replace(/`([^`]+)`/g, '<code>$1</code>')
}

const generateSessionTitle = (userMessage) => {
  return userMessage.length > 30 ? userMessage.substring(0, 30) + '...' : userMessage
}

const toggleSidebar = () => {
  sidebarCollapsed.value = !sidebarCollapsed.value
}

/* ---------- 本地存储管理 ---------- */
const loadSessions = () => {
  try {
    const stored = localStorage.getItem(STORAGE_KEY_SESSIONS)
    if (stored) {
      sessions.value = JSON.parse(stored).sort((a, b) => b.updatedAt - a.updatedAt)
      if (sessions.value.length > 0 && !sessionId.value) {
        sessionId.value = sessions.value[0].id
      }
    }
  } catch (e) {
    console.error('加载会话列表失败:', e)
    sessions.value = []
  }
}

const saveSessions = () => {
  try {
    localStorage.setItem(STORAGE_KEY_SESSIONS, JSON.stringify(sessions.value))
  } catch (e) {
    console.error('保存会话列表失败:', e)
  }
}

const loadMessages = (id) => {
  try {
    const stored = localStorage.getItem(`${STORAGE_KEY_MESSAGES}_${id}`)
    messages.value = stored ? JSON.parse(stored) : []
    scrollToBottom()
  } catch (e) {
    console.error('加载消息失败:', e)
    messages.value = []
  }
}

const saveMessages = (id) => {
  try {
    localStorage.setItem(`${STORAGE_KEY_MESSAGES}_${id}`, JSON.stringify(messages.value))
  } catch (e) {
    console.error('保存消息失败:', e)
  }
}

/* ---------- 会话管理 ---------- */
const newSession = () => {
  const id = Date.now().toString()
  const newSession = {
    id,
    title: '新对话',
    createdAt: Date.now(),
    updatedAt: Date.now()
  }
  sessions.value.unshift(newSession)
  sessionId.value = id
  messages.value = []
  saveSessions()
  scrollToBottom()
  inputRef.value?.focus()
}

const switchSession = (id) => {
  if (sessionId.value === id) return
  if (sessionId.value) {
    saveMessages(sessionId.value)
  }
  sessionId.value = id
  loadMessages(id)
}

const deleteSession = (id) => {
  dialog.warning({
    title: '确认删除',
    content: '确定要删除这个会话吗？此操作不可恢复。',
    positiveText: '删除',
    negativeText: '取消',
    onPositiveClick: () => {
      const index = sessions.value.findIndex(s => s.id === id)
      if (index !== -1) {
        sessions.value.splice(index, 1)
        localStorage.removeItem(`${STORAGE_KEY_MESSAGES}_${id}`)
        saveSessions()
        if (sessionId.value === id) {
          if (sessions.value.length > 0) {
            sessionId.value = sessions.value[0].id
            loadMessages(sessionId.value)
          } else {
            sessionId.value = null
            messages.value = []
          }
        }
        message.success('会话已删除')
      }
    }
  })
}

const updateSessionTitle = (id, title) => {
  const session = sessions.value.find(s => s.id === id)
  if (session) {
    session.title = title
    session.updatedAt = Date.now()
    saveSessions()
  }
}

/* ---------- 输入处理 ---------- */
const handleKeyDown = (e) => {
  if (e.key === 'Enter' && !e.shiftKey) {
    e.preventDefault()
    send()
  }
}

const handleInput = () => {
  if (inputRef.value) {
    inputRef.value.style.height = 'auto'
    inputRef.value.style.height = inputRef.value.scrollHeight + 'px'
  }
}

/* ---------- 监听会话变化 ---------- */
watch(sessionId, (newId, oldId) => {
  if (oldId && oldId !== newId) {
    saveMessages(oldId)
  }
  if (newId) {
    loadMessages(newId)
  }
})

/* ---------- 发送消息 ---------- */
const send = async () => {
  if (!input.value.trim() || answering.value) return

  const userMsg = input.value.trim()
  input.value = ''
  if (inputRef.value) {
    inputRef.value.style.height = 'auto'
  }

  if (!sessionId.value) {
    newSession()
    await nextTick()
  }

  if (messages.value.length === 0) {
    updateSessionTitle(sessionId.value, generateSessionTitle(userMsg))
  }

  const userMessage = { role: 'user', content: userMsg, ts: Date.now() }
  messages.value.push(userMessage)
  saveMessages(sessionId.value)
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

    if (!res.ok) {
      throw new Error(`HTTP error! status: ${res.status}`)
    }

    const reader = res.body.getReader()
    const decoder = new TextDecoder()
    let done = false

    while (!done) {
      const { value, done: readerDone } = await reader.read()
      done = readerDone

      if (value) {
        const raw = decoder.decode(value, { stream: true })
        const chunk = raw
          .replace(/^data:\s?/gm, '')
          .replace(/\n/g, ' ')
          .replace(/([。！？\.!?])\s*/g, '$1\n')
          .trim()

        if (chunk) {
          assistantMsg.content += chunk
          saveMessages(sessionId.value)
          scrollToBottom()
        }
      }
    }

    if (currentSession.value) {
      currentSession.value.updatedAt = Date.now()
      sessions.value.sort((a, b) => b.updatedAt - a.updatedAt)
      saveSessions()
    }
  } catch (e) {
    assistantMsg.content = '【网络错误】' + e.message
    message.error('发送失败: ' + e.message)
  } finally {
    answering.value = false
    saveMessages(sessionId.value)
    inputRef.value?.focus()
  }
}

/* ---------- 初始化 ---------- */
onMounted(() => {
  loadSessions()
  if (sessionId.value) {
    loadMessages(sessionId.value)
  }
  inputRef.value?.focus()
})
</script>

<style scoped>
.chat-app {
  display: flex;
  height: 100vh;
  background: #f5f5f7;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Helvetica Neue', Arial, sans-serif;
}

/* 侧边栏收起按钮 */
.sidebar-toggle {
  position: absolute;
  left: -12px;
  top: 50%;
  transform: translateY(-50%);
  z-index: 100;
  width: 24px;
  height: 48px;
  background: #ffffff;
  border: 1px solid #e5e5e7;
  border-left: none;
  border-radius: 0 12px 12px 0;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #1d1d1f;
  transition: all 0.3s;
  box-shadow: 2px 0 8px rgba(0, 0, 0, 0.1);
}

.sidebar-toggle:hover {
  background: #f5f5f7;
  box-shadow: 2px 0 12px rgba(0, 0, 0, 0.15);
}

.sidebar.collapsed ~ .main-content .sidebar-toggle {
  left: -12px;
  border-left: 1px solid #e5e5e7;
  border-radius: 12px 0 0 12px;
}

/* 侧边栏 */
.sidebar {
  width: 280px;
  background: #f8f8fa;
  border-right: 1px solid #e5e5e7;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  transition: all 0.3s ease;
}

.sidebar.collapsed {
  width: 0;
  border-right: none;
  overflow: hidden;
}

.sidebar-header {
  padding: 16px;
  border-bottom: 1px solid #e5e5e7;
  transition: opacity 0.3s;
}

.sidebar.collapsed .sidebar-header {
  opacity: 0;
  pointer-events: none;
}

.new-chat-btn {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 12px 16px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 12px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s;
}

.new-chat-btn:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.3);
}

.sidebar-content {
  flex: 1;
  overflow-y: auto;
  padding: 8px;
  transition: opacity 0.3s;
}

.sidebar.collapsed .sidebar-content {
  opacity: 0;
  pointer-events: none;
}

.session-list {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.session-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 16px;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.2s;
  position: relative;
}

.session-item:hover {
  background: #ffffff;
}

.session-item.active {
  background: #ffffff;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}

.session-info {
  flex: 1;
  min-width: 0;
}

.session-title {
  font-size: 14px;
  font-weight: 500;
  color: #1d1d1f;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  margin-bottom: 4px;
}

.session-time {
  font-size: 12px;
  color: #86868b;
}

.delete-session-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 24px;
  height: 24px;
  border: none;
  background: transparent;
  color: #86868b;
  cursor: pointer;
  border-radius: 4px;
  opacity: 0;
  transition: all 0.2s;
}

.session-item:hover .delete-session-btn {
  opacity: 1;
}

.delete-session-btn:hover {
  background: #e5e5e7;
  color: #1d1d1f;
}

.empty-sessions {
  padding: 40px 20px;
  text-align: center;
  color: #86868b;
  font-size: 14px;
}

/* 主内容区 */
.main-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  position: relative;
}

.chat-container {
  flex: 1;
  overflow-y: auto;
  padding: 24px;
  background: #ffffff;
}

.messages-wrapper {
  max-width: 800px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 24px;
}

/* 空状态 */
.empty-chat {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 100%;
  min-height: 400px;
  text-align: center;
}

.empty-icon {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  margin-bottom: 24px;
}

.empty-chat h2 {
  font-size: 24px;
  font-weight: 600;
  color: #1d1d1f;
  margin: 0 0 8px 0;
}

.empty-chat p {
  font-size: 16px;
  color: #86868b;
  margin: 0;
}

/* 消息项 */
.message-item {
  display: flex;
  gap: 12px;
  align-items: flex-start;
}

.message-item.user {
  flex-direction: row-reverse;
}

.message-avatar {
  flex-shrink: 0;
}

.avatar-circle {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.avatar-circle.user {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.avatar-circle.assistant {
  background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
  color: white;
}

.avatar-icon {
  display: block;
}

.message-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.message-item.user .message-content {
  align-items: flex-end;
}

.message-bubble {
  max-width: 80%;
  padding: 12px 16px;
  border-radius: 16px;
  word-wrap: break-word;
  line-height: 1.6;
}

.message-bubble.user {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border-bottom-right-radius: 4px;
}

.message-bubble.assistant {
  background: #f5f5f7;
  color: #1d1d1f;
  border-bottom-left-radius: 4px;
}

.message-text {
  font-size: 15px;
  white-space: pre-wrap;
}

.message-text :deep(code) {
  background: rgba(0, 0, 0, 0.1);
  padding: 2px 6px;
  border-radius: 4px;
  font-family: 'Monaco', 'Menlo', monospace;
  font-size: 13px;
}

.message-bubble.user .message-text :deep(code) {
  background: rgba(255, 255, 255, 0.2);
}

.message-time {
  font-size: 12px;
  color: #86868b;
  padding: 0 4px;
}

/* 输入指示器 */
.typing-indicator {
  display: flex;
  gap: 4px;
  padding: 4px 0;
}

.typing-indicator span {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #86868b;
  animation: typing 1.4s infinite;
}

.typing-indicator span:nth-child(2) {
  animation-delay: 0.2s;
}

.typing-indicator span:nth-child(3) {
  animation-delay: 0.4s;
}

@keyframes typing {
  0%, 60%, 100% {
    transform: translateY(0);
    opacity: 0.7;
  }
  30% {
    transform: translateY(-10px);
    opacity: 1;
  }
}

/* 输入区域 */
.input-area {
  padding: 20px 24px;
  background: #ffffff;
  border-top: 1px solid #e5e5e7;
}

.input-wrapper {
  max-width: 800px;
  margin: 0 auto;
}

.input-box {
  display: flex;
  align-items: flex-end;
  gap: 12px;
  padding: 12px 16px;
  background: #f5f5f7;
  border-radius: 24px;
  border: 2px solid transparent;
  transition: all 0.2s;
}

.input-box:focus-within {
  border-color: #667eea;
  background: #ffffff;
  box-shadow: 0 0 0 4px rgba(102, 126, 234, 0.1);
}

.input-textarea {
  flex: 1;
  border: none;
  background: transparent;
  resize: none;
  outline: none;
  font-size: 15px;
  line-height: 1.5;
  color: #1d1d1f;
  max-height: 200px;
  overflow-y: auto;
  font-family: inherit;
}

.input-textarea::placeholder {
  color: #86868b;
}

.send-button {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  border: none;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  transition: all 0.2s;
}

.send-button:hover:not(:disabled) {
  transform: scale(1.05);
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.3);
}

.send-button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

/* 滚动条 */
.chat-container::-webkit-scrollbar,
.sidebar-content::-webkit-scrollbar {
  width: 6px;
}

.chat-container::-webkit-scrollbar-track,
.sidebar-content::-webkit-scrollbar-track {
  background: transparent;
}

.chat-container::-webkit-scrollbar-thumb,
.sidebar-content::-webkit-scrollbar-thumb {
  background: #d1d1d6;
  border-radius: 3px;
}

.chat-container::-webkit-scrollbar-thumb:hover,
.sidebar-content::-webkit-scrollbar-thumb:hover {
  background: #a1a1a6;
}

/* 响应式 */
@media (max-width: 768px) {
  .sidebar {
    width: 240px;
  }

  .message-bubble {
    max-width: 90%;
  }

  .chat-container {
    padding: 16px;
  }
}
</style>
