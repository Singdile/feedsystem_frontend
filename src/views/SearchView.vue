<script setup lang="ts">
import { onMounted, ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { searchUsers, type UserSummary } from '../api/user'

const route = useRoute()
const router = useRouter()
const query = ref('')
const results = ref<UserSummary[]>([])
const loading = ref(false)
const searched = ref(false)
const error = ref('')

async function submit() {
  const value = query.value.trim()
  if (!value || loading.value) return
  loading.value = true
  error.value = ''
  await router.replace({ name: 'search', query: { q: value } })
  try {
    results.value = await searchUsers(value)
    searched.value = true
  } catch (e) {
    error.value = (e as Error).message
  } finally {
    loading.value = false
  }
}

function avatarChar(name: string) {
  return (name || '?').charAt(0).toUpperCase()
}

onMounted(() => {
  const initial = typeof route.query.q === 'string' ? route.query.q.trim() : ''
  if (initial) {
    query.value = initial
    submit()
  }
})
</script>

<template>
  <div class="page container search-page">
    <header class="search-head">
      <h1>搜索创作者</h1>
      <p>按用户名查找账号并进入公开主页。</p>
    </header>

    <form class="search-form" role="search" @submit.prevent="submit">
      <label class="sr-only" for="creator-search">用户名</label>
      <input
        id="creator-search"
        v-model="query"
        class="input"
        type="search"
        autocomplete="off"
        placeholder="输入用户名"
        autofocus
      />
      <button class="btn btn-primary" type="submit" :disabled="!query.trim() || loading">
        {{ loading ? '搜索中…' : '搜索' }}
      </button>
    </form>

    <div v-if="error" class="alert alert-error" role="alert">{{ error }}</div>

    <div v-if="loading" class="loading-inline">
      <span class="spinner" aria-hidden="true"></span>正在查找…
    </div>
    <div v-else-if="searched && results.length === 0" class="state">
      <p class="state-title">没有找到相关用户</p>
      <p class="state-hint">换一个用户名或缩短关键词再试。</p>
    </div>
    <ul v-else-if="results.length" class="results" aria-label="搜索结果">
      <li v-for="user in results" :key="user.id">
        <router-link
          class="result"
          :to="{ name: 'author', params: { id: user.id }, query: { name: user.username } }"
        >
          <span class="avatar" aria-hidden="true">{{ avatarChar(user.username) }}</span>
          <span class="identity">
            <strong>@{{ user.username }}</strong>
            <span>{{ user.bio || '这个创作者还没有填写简介' }}</span>
          </span>
          <span class="view">查看主页</span>
        </router-link>
      </li>
    </ul>
  </div>
</template>

<style scoped>
.search-page {
  max-width: 840px;
}

.search-head {
  margin-bottom: var(--sp-6);
}

.search-head h1 {
  margin: 0;
  font-size: var(--font-size-2xl);
  line-height: var(--line-tight);
  color: var(--signal);
}

.search-head p {
  margin: var(--sp-2) 0 0;
  color: var(--text-3);
  font-size: var(--font-size-sm);
}

.search-form {
  display: grid;
  grid-template-columns: 1fr auto;
  gap: var(--sp-3);
  padding-bottom: var(--sp-6);
  border-bottom: 1px solid var(--border);
  margin-bottom: var(--sp-5);
}

.results {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: var(--sp-2);
}

.result {
  display: grid;
  grid-template-columns: auto 1fr auto;
  align-items: center;
  gap: var(--sp-4);
  padding: var(--sp-4);
  border: 1px solid var(--border);
  background: var(--surface);
  transition: var(--trans-colors);
}

.result:hover {
  border-color: var(--signal);
  background: var(--surface-hover);
}

.avatar {
  width: 46px;
  height: 46px;
  display: grid;
  place-items: center;
  border: 1px solid var(--border-strong);
  background: var(--surface-2);
  color: var(--signal);
  font-weight: 800;
}

.identity {
  min-width: 0;
  display: flex;
  flex-direction: column;
}

.identity strong {
  overflow: hidden;
  text-overflow: ellipsis;
}

.identity span,
.view {
  color: var(--text-3);
  font-size: var(--font-size-sm);
}

.view {
  color: var(--signal);
}

.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}

@media (max-width: 640px) {
  .search-form {
    grid-template-columns: 1fr;
  }
  .result {
    grid-template-columns: auto 1fr;
  }
  .view {
    display: none;
  }
}
</style>
