<template>
  <n-config-provider :theme="theme" style="height:100vh">
    <n-message-provider>
      <n-dialog-provider>
        <ChatApp />
      </n-dialog-provider>
    </n-message-provider>
  </n-config-provider>
</template>

<script setup>
import { ref, computed } from 'vue'
import { darkTheme } from 'naive-ui'
import ChatApp from './ChatApp.vue'

/* ---------- 主题 ---------- */
const isDark = ref(false)
if (typeof window !== 'undefined') {
  try {
    isDark.value = localStorage.getItem('theme') === 'dark'
  } catch (e) {
    console.warn('读取主题设置失败:', e)
  }
}
const theme = computed(() => isDark.value ? darkTheme : null)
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
