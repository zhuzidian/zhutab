<script setup>
import { ref, onMounted, h } from 'vue'
import { NTree, NInput } from 'naive-ui'

const bookmarkTree = ref([])
const pattern = ref('')

// 获取 Chrome 内置图标 (MV3)
function getFavicon(url) {
  if (typeof chrome !== 'undefined' && chrome.runtime?.getURL) {
    const iconUrl = new URL(chrome.runtime.getURL('/_favicon/'))
    iconUrl.searchParams.set('pageUrl', url)
    iconUrl.searchParams.set('size', '32')
    return iconUrl.toString()
  }
  return ''
}

// 自定义节点渲染：书签渲染为带图标的链接，文件夹渲染为纯文本
function renderLabel({ option }) {
  if (option.url) {
    const favicon = getFavicon(option.url)
    return h(
      'a',
      {
        href: option.url,
        target: '_blank',
        rel: 'noopener noreferrer',
        class: 'tree-link',
        onClick: (e) => e.stopPropagation()
      },
      [
        favicon ? h('img', { src: favicon, class: 'favicon', alt: '' }) : null,
        h('span', { class: 'node-text' }, option.title || option.url)
      ]
    )
  }
  return h('span', { class: 'tree-folder' }, option.title)
}

// 自定义搜索规则：同时匹配标题和网址
function filterBookmark(keyword, node) {
  const kw = keyword.trim().toLowerCase()
  const title = (node.title || '').toLowerCase()
  const url = (node.url || '').toLowerCase()
  return title.includes(kw) || url.includes(kw)
}

onMounted(() => {
  if (typeof chrome !== 'undefined' && chrome.bookmarks) {
    chrome.bookmarks.getTree((tree) => {
      // 严格保持书签栏的原始顺序
      bookmarkTree.value = tree[0]?.children?.[0]?.children || []
    })
  } else {
    // 本地 npm run dev 预览用的测试数据
    bookmarkTree.value = [
      {
        id: '10',
        title: '常用工具',
        children: [
          { id: '11', title: 'GitHub', url: 'https://github.com' },
          { id: '12', title: 'Vue 文档', url: 'https://cn.vuejs.org' }
        ]
      },
      { id: '20', title: 'Google', url: 'https://www.google.com' }
    ]
  }
})
</script>

<template>
  <div class="layout">
    <!-- 左侧书签栏 -->
    <aside class="sidebar">
      <div class="search-box">
        <n-input
          v-model:value="pattern"
          placeholder="搜索书签或网址..."
          clearable
          size="small"
        />
      </div>

      <div class="tree-container">
        <n-tree
          :data="bookmarkTree"
          key-field="id"
          label-field="title"
          children-field="children"
          :pattern="pattern"
          :filter="filterBookmark"
          :show-irrelevant-nodes="false"
          :render-label="renderLabel"
          :animated="false"
          block-line
          expand-on-click
        />
      </div>
    </aside>

    <!-- 右侧主内容区 -->
    <main class="main-content">
      还没想好
    </main>
  </div>
</template>

<style>
body {
  margin: 0;
  font-family: system-ui, -apple-system, sans-serif;
}
</style>

<style scoped>
.layout {
  display: flex;
  height: 100vh;
}

.sidebar {
  width: 260px;
  border-right: 1px solid #efeff5;
  display: flex;
  flex-direction: column;
  flex-shrink: 0;
  background: #fafafc;
}

.search-box {
  padding: 12px 12px 8px;
}

.tree-container {
  flex: 1;
  overflow-y: auto;
  padding: 0 8px 16px;
}

:deep(.tree-link),
:deep(.tree-folder) {
  display: flex;
  align-items: center;
  gap: 8px;
  width: 100%;
  overflow: hidden;
  text-decoration: none;
  color: #333639;
  font-size: 13px;
}

:deep(.tree-folder) {
  font-weight: 500;
}

:deep(.favicon) {
  width: 16px;
  height: 16px;
  flex-shrink: 0;
}

:deep(.node-text) {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.main-content {
  flex: 1;
  padding: 32px 40px;
}
</style>