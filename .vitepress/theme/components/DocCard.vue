<template>
  <div class="doc-card-wrapper h-full">
    <a
      :href="doc.docUrl"
      target="_blank"
      class="flex h-full cursor-pointer flex-col gap-3 rounded-xl border border-solid border-transparent bg-card-light p-4 transition-all hover:-translate-y-1 hover:shadow-xl hover:border-primary/50 dark:bg-card-dark dark:hover:border-primary/50"
    >
      <!-- 封面图片 16:9 -->
      <div class="cover-image-wrapper relative w-full rounded-lg" style="background-color: #e5e7eb;">
        <img class="cover-image-inner absolute inset-0 w-full h-full rounded-lg"
          :src="getCoverUrl()" alt="cover" />
      </div>

      <div class="flex flex-1 flex-col">
        <p class="text-base font-semibold leading-normal">{{ doc.title }}</p>
        <p class="mt-1 flex-1 text-sm text-slate-600 dark:text-slate-300 line-clamp-2">{{ doc.description }}</p>
      </div>

      <div class="mt-2 flex flex-wrap gap-1">
        <span v-for="cat in doc.categories" :key="cat" :class="getCategoryClass(cat)">{{ cat }}</span>
        <span v-for="(tag, index) in doc.tags.slice(0, 3)" :key="tag" :class="getTagClass(index)">
          {{ tag }}
        </span>
      </div>

      <!-- 作者和日期 -->
      <div class="mt-2 flex items-center justify-between text-xs text-slate-500 dark:text-slate-400">
        <span class="flex items-center gap-1">
          <AppIcon name="person" class="text-sm" />
          {{ doc.author }}
        </span>
        <span>{{ formatDate(doc.date) }}</span>
      </div>
    </a>
  </div>
</template>

<script setup lang="ts">
import type { Doc } from '../../data/docs.data'

const props = defineProps<{ doc: Doc }>()

const colorStyles = [
  { bg: 'bg-blue-100',   text: 'text-blue-800',   darkBg: 'dark:bg-blue-900',   darkText: 'dark:text-blue-200'   },
  { bg: 'bg-red-100',    text: 'text-red-800',    darkBg: 'dark:bg-red-900',    darkText: 'dark:text-red-200'    },
  { bg: 'bg-yellow-100', text: 'text-yellow-800', darkBg: 'dark:bg-yellow-900', darkText: 'dark:text-yellow-200' },
  { bg: 'bg-green-100',  text: 'text-green-800',  darkBg: 'dark:bg-green-900',  darkText: 'dark:text-green-200'  },
  { bg: 'bg-purple-100', text: 'text-purple-800', darkBg: 'dark:bg-purple-900', darkText: 'dark:text-purple-200' },
  { bg: 'bg-pink-100',   text: 'text-pink-800',   darkBg: 'dark:bg-pink-900',   darkText: 'dark:text-pink-200'   },
  { bg: 'bg-indigo-100', text: 'text-indigo-800', darkBg: 'dark:bg-indigo-900', darkText: 'dark:text-indigo-200' },
  { bg: 'bg-teal-100',   text: 'text-teal-800',   darkBg: 'dark:bg-teal-900',   darkText: 'dark:text-teal-200'   },
  { bg: 'bg-orange-100', text: 'text-orange-800', darkBg: 'dark:bg-orange-900', darkText: 'dark:text-orange-200' },
  { bg: 'bg-cyan-100',   text: 'text-cyan-800',   darkBg: 'dark:bg-cyan-900',   darkText: 'dark:text-cyan-200'   },
]

function hashString(str: string): number {
  let hash = 0
  for (let i = 0; i < str.length; i++) {
    const char = str.charCodeAt(i)
    hash = ((hash << 5) - hash) + char
    hash = hash & hash
  }
  return Math.abs(hash)
}

function getCategoryClass(category: string) {
  const color = colorStyles[hashString(category) % colorStyles.length]
  return `inline-block rounded px-2 py-0.5 text-xs font-medium ${color.bg} ${color.text} ${color.darkBg} ${color.darkText}`
}

function getTagClass(index: number) {
  const color = colorStyles[(index + 3) % colorStyles.length]
  return `inline-block rounded px-2 py-0.5 text-xs font-medium ${color.bg} ${color.text} ${color.darkBg} ${color.darkText}`
}

function getCoverUrl() {
  const defaultImages: Record<string, string> = {
    '前端开发': '/images/covers/frontend.svg',
    '后端开发': '/images/covers/backend.svg',
    '人工智能': '/images/covers/ai.svg',
    '计算机基础': '/images/covers/cs-basics.svg',
  }
  const firstCategory = props.doc.categories && props.doc.categories.length > 0 ? props.doc.categories[0] : ''
  return props.doc.cover || defaultImages[firstCategory] || defaultImages['计算机基础']
}

function formatDate(dateStr: string) {
  try { return new Date(dateStr).toLocaleDateString('zh-CN') } catch { return dateStr }
}
</script>

<style scoped>
.cover-image-wrapper {
  position: relative !important;
  width: 100% !important;
  padding-bottom: 56.25% !important;
  overflow: hidden !important;
  border-radius: 0.5rem;
}
.cover-image-inner {
  position: absolute !important;
  inset: 0 !important;
  width: 100% !important;
  height: 100% !important;
}
.line-clamp-2 {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
</style>
