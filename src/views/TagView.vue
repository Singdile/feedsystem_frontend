<script setup lang="ts">
import { computed, nextTick, onMounted, onUnmounted, ref, watch } from 'vue'
import { useRoute } from 'vue-router'
import { listFeedByTag } from '../api/feed'
import type { VideoView } from '../api/types'
import VideoCard from '../components/VideoCard.vue'

const route = useRoute()
const tagName = computed(() => decodeURIComponent(String(route.params.name || '')).replace(/^#/, '').trim())
const items = ref<VideoView[]>([])
const nextCursor = ref('')
const loading = ref(false)
const done = ref(false)
const error = ref('')
const sentinel = ref<HTMLElement | null>(null)

async function loadMore() {
  if (!tagName.value || loading.value || done.value) return
  loading.value = true
  error.value = ''
  try {
    const res = await listFeedByTag(tagName.value, nextCursor.value, 12)
    items.value.push(...res.items)
    nextCursor.value = res.next_cursor
    done.value = !res.next_cursor || res.items.length === 0
  } catch (e) {
    error.value = (e as Error).message
  } finally {
    loading.value = false
  }
}

function reset() {
  items.value = []
  nextCursor.value = ''
  done.value = false
  error.value = ''
}

let observer: IntersectionObserver | null = null
function setupObserver() {
  observer?.disconnect()
  observer = new IntersectionObserver(
    (entries) => {
      if (entries.some((entry) => entry.isIntersecting)) loadMore()
    },
    { rootMargin: '600px 0px' },
  )
  if (sentinel.value) observer.observe(sentinel.value)
}

watch(tagName, async () => {
  reset()
  await nextTick()
  setupObserver()
  loadMore()
})

onMounted(() => {
  setupObserver()
  loadMore()
})
onUnmounted(() => observer?.disconnect())
</script>

<template>
  <div class="page container">
    <div class="tag-head">
      <div>
        <p class="tag-mark" aria-hidden="true">#</p>
        <div>
          <h1>{{ tagName }}</h1>
          <p>按发布时间浏览这个话题下的视频</p>
        </div>
      </div>
      <router-link to="/" class="btn btn-ghost btn-sm">返回时间线</router-link>
    </div>

    <div v-if="error" class="alert alert-error" role="alert">
      {{ error }}
      <button class="retry" type="button" @click="loadMore">重试</button>
    </div>

    <div v-if="done && items.length === 0 && !loading" class="state">
      <p class="state-title">这个话题还没有视频</p>
      <p class="state-hint">发布视频时在简介中加入 #{{ tagName }}，它就会出现在这里。</p>
      <router-link to="/publish" class="btn btn-primary">发布视频</router-link>
    </div>
    <div v-else class="grid">
      <VideoCard v-for="video in items" :key="video.id" :video="video" />
    </div>

    <div ref="sentinel" class="loading-inline" aria-live="polite">
      <span v-if="loading" class="spinner" aria-hidden="true"></span>
      <template v-if="loading">加载中…</template>
      <template v-else-if="done && items.length">已经到底了</template>
    </div>
  </div>
</template>

<style scoped>
.tag-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: var(--sp-5);
  padding: var(--sp-5) 0 var(--sp-6);
  border-bottom: 1px solid var(--border);
  margin-bottom: var(--sp-6);
}

.tag-head > div {
  display: flex;
  align-items: center;
  gap: var(--sp-4);
  min-width: 0;
}

.tag-mark {
  width: 56px;
  height: 56px;
  display: grid;
  place-items: center;
  flex: none;
  margin: 0;
  border: 1px solid var(--signal);
  color: var(--signal);
  font-size: var(--font-size-2xl);
  font-weight: 800;
}

.tag-head h1,
.tag-head p {
  margin: 0;
}

.tag-head h1 {
  font-size: var(--font-size-2xl);
  overflow-wrap: anywhere;
}

.tag-head div p:not(.tag-mark) {
  margin-top: var(--sp-1);
  color: var(--text-3);
  font-size: var(--font-size-sm);
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: var(--sp-5);
}

.retry {
  margin-left: var(--sp-3);
  color: var(--text);
  text-decoration: underline;
}

@media (max-width: 640px) {
  .tag-head {
    align-items: flex-start;
  }
  .tag-mark {
    width: 46px;
    height: 46px;
  }
  .grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: var(--sp-3);
  }
}
</style>
