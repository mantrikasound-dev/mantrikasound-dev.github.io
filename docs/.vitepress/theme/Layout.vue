<script setup lang="ts">
import { Content, useData } from 'vitepress'
import DefaultTheme from 'vitepress/theme'
import Landing from './components/Landing.vue'
import OfflineRender from './components/OfflineRender.vue'
import MantrikaTools from './components/MantrikaTools.vue'
import Legal from './components/Legal.vue'
import MtkCredits from './components/MtkCredits.vue'

const { Layout } = DefaultTheme
const { frontmatter, page } = useData()
</script>

<template>
  <!-- 直接渲染主题注册的 404 页面，避免默认布局使用内置的 NotFound。 -->
  <Content v-if="page.isNotFound" />
  <Landing v-else-if="frontmatter.layout === 'landing'" />
  <OfflineRender v-else-if="frontmatter.layout === 'offline-render'" />
  <MantrikaTools v-else-if="frontmatter.layout === 'mantrika-tools'" />
  <Legal v-else-if="frontmatter.layout === 'legal'" />
  <Layout v-else>
    <!-- 有侧栏时 VitePress 会隐藏默认页脚，署名放在文档翻页导航之后。 -->
    <template #doc-after>
      <MtkCredits class="doc-credits" />
    </template>
  </Layout>
</template>

<style scoped>
.doc-credits { margin-top: 2rem; }
</style>
