<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue'

interface ListItem {
  background: string
}

const MAX_ITEMS = 50
const BATCH_SIZE = 10
const list = ref<ListItem[]>([{ background: 'rgb(233,32,38)' }])
const loading = ref(false)
let ticking = false

function randomColor(): string {
  const red = Math.floor(Math.random() * 256)
  const green = Math.floor(Math.random() * 256)
  const blue = Math.floor(Math.random() * 256)

  return `rgb(${red},${green},${blue})`
}

function getList(num: number): Promise<ListItem[]> {
  const delay = Math.floor(Math.random() * 5000)

  return new Promise((resolve) => {
    window.setTimeout(() => {
      resolve(
        Array.from({ length: num }, () => ({
          background: randomColor(),
        }))
      )
    }, delay)
  })
}

async function loadMore(replace = false): Promise<void> {
  if (loading.value) {
    return
  }

  const currentCount = replace ? 0 : list.value.length
  if (currentCount >= MAX_ITEMS) {
    return
  }

  const nextSize = Math.min(BATCH_SIZE, MAX_ITEMS - currentCount)
  if (nextSize <= 0) {
    return
  }

  loading.value = true

  try {
    const nextList = await getList(nextSize)
    list.value = replace ? nextList : [...list.value, ...nextList]
  } finally {
    loading.value = false
  }
}

function hasScrolledPastHalf(): boolean {
  if (loading.value || list.value.length >= MAX_ITEMS) {
    return false
  }

  const doc = document.documentElement
  const scrollTop = window.scrollY || doc.scrollTop
  const viewportBottom = scrollTop + window.innerHeight

  return viewportBottom / doc.scrollHeight >= 0.5
}

function onScroll(): void {
  if (ticking) {
    return
  }

  ticking = true
  window.requestAnimationFrame(() => {
    ticking = false

    if (hasScrolledPastHalf()) {
      void loadMore()
    }
  })
}

onMounted(() => {
  void loadMore(true)
  window.addEventListener('scroll', onScroll, { passive: true })
})

onBeforeUnmount(() => {
  window.removeEventListener('scroll', onScroll)
})
</script>

<template>
  <section class="list-page">
    <div
      v-for="(item, index) in list"
      :key="`${index}-${item.background}`"
      class="list-item"
      :style="{ background: item.background }"
    >
      {{ index }}
    </div>

    <div v-if="loading" class="loading">Loading...</div>
  </section>
</template>

<style scoped>
.list-page {
  width: 100%;
}

.list-item {
  width: 100%;
  height: 500px;
  display: flex;
  justify-content: center;
  align-items: flex-start;
  padding-top: 20px;
  font-size: 48px;
  line-height: 1;
  color: #111;
}

.loading {
  width: 100%;
  padding: 20px 0 40px;
  text-align: center;
  font-size: 24px;
  font-weight: 600;
  color: #444;
}
</style>
