<script setup lang="ts">
import { darkTheme, type GlobalThemeOverrides } from 'naive-ui'
import { computed, onMounted, onUnmounted } from 'vue'
import { useThemeStore } from '@/stores/useThemeStore'

const themeStore = useThemeStore()
const theme = computed(() => themeStore.isDark ? darkTheme : null)

// 弹层外观与自写弹层共用 --popup-* 变量（见 styles/popup.css）
const themeOverrides: GlobalThemeOverrides = {
  common: {
    primaryColor: '#5865f2', primaryColorHover: '#4752c4', primaryColorPressed: '#3b44af',
    boxShadow2: 'var(--popup-shadow)',
    boxShadow3: 'var(--popup-shadow)',
  },
  Dialog: { color: 'var(--popup-bg)', borderRadius: '10px' },
  Popover: { color: 'var(--popup-bg)', borderRadius: '8px' },
  Dropdown: { color: 'var(--popup-bg)', borderRadius: '8px', optionColorHover: 'var(--popup-hover)' },
  Message: { color: 'var(--popup-bg)', colorInfo: 'var(--popup-bg)', colorSuccess: 'var(--popup-bg)', colorWarning: 'var(--popup-bg)', colorError: 'var(--popup-bg)', colorLoading: 'var(--popup-bg)' },
}

// 兜底：文件被拖到落区之外时，阻止浏览器离开应用、直接打开该文件
function preventWindowFileDrop(e: DragEvent): void {
  if (!Array.from(e.dataTransfer?.types ?? []).includes('Files')) return
  e.preventDefault()
}

onMounted(() => {
  themeStore.init()
  window.addEventListener('dragover', preventWindowFileDrop)
  window.addEventListener('drop', preventWindowFileDrop)
})

onUnmounted(() => {
  window.removeEventListener('dragover', preventWindowFileDrop)
  window.removeEventListener('drop', preventWindowFileDrop)
})
</script>

<template>
  <n-config-provider :theme="theme" :theme-overrides="themeOverrides">
    <n-message-provider>
      <n-dialog-provider>
        <router-view />
      </n-dialog-provider>
    </n-message-provider>
  </n-config-provider>
</template>
