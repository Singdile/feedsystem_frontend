<script setup lang="ts">
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { changePassword } from '../api/user'
import { useAuthStore } from '../stores/auth'

const router = useRouter()
const auth = useAuthStore()
const password = ref('')
const confirm = ref('')
const loading = ref(false)
const error = ref('')

async function submit() {
  error.value = ''
  if (password.value.length < 6) {
    error.value = '新密码至少 6 位'
    return
  }
  if (password.value !== confirm.value) {
    error.value = '两次输入的密码不一致'
    return
  }
  loading.value = true
  try {
    await changePassword(password.value)
    await auth.logout()
    router.replace({ name: 'login', query: { password_changed: '1' } })
  } catch (e) {
    error.value = (e as Error).message
    loading.value = false
  }
}
</script>

<template>
  <div class="page container settings-page">
    <header class="settings-head">
      <h1>账号设置</h1>
      <p>当前账号：@{{ auth.account?.username }}</p>
    </header>

    <form class="settings-panel" @submit.prevent="submit" novalidate>
      <div class="panel-head">
        <h2>修改密码</h2>
        <p>保存后将退出当前登录，请使用新密码重新登录。</p>
      </div>

      <div v-if="error" class="alert alert-error" role="alert">{{ error }}</div>

      <div class="field">
        <label for="new-password">新密码</label>
        <input
          id="new-password"
          v-model="password"
          class="input"
          type="password"
          autocomplete="new-password"
          minlength="6"
        />
      </div>
      <div class="field">
        <label for="confirm-password">确认新密码</label>
        <input
          id="confirm-password"
          v-model="confirm"
          class="input"
          type="password"
          autocomplete="new-password"
          minlength="6"
        />
      </div>

      <div class="actions">
        <router-link to="/me" class="btn btn-ghost">取消</router-link>
        <button class="btn btn-primary" type="submit" :disabled="loading">
          <span v-if="loading" class="spinner" aria-hidden="true"></span>
          {{ loading ? '保存中…' : '保存新密码' }}
        </button>
      </div>
    </form>
  </div>
</template>

<style scoped>
.settings-page {
  max-width: 720px;
}

.settings-head {
  padding-bottom: var(--sp-5);
  border-bottom: 1px solid var(--border);
  margin-bottom: var(--sp-6);
}

.settings-head h1,
.settings-head p,
.panel-head h2,
.panel-head p {
  margin: 0;
}

.settings-head h1 {
  color: var(--signal);
  font-size: var(--font-size-2xl);
}

.settings-head p,
.panel-head p {
  margin-top: var(--sp-1);
  color: var(--text-3);
  font-size: var(--font-size-sm);
}

.settings-panel {
  padding: var(--sp-6);
  border: 1px solid var(--border-strong);
  background: var(--surface);
}

.panel-head {
  margin-bottom: var(--sp-6);
}

.panel-head h2 {
  font-size: var(--font-size-xl);
}

.actions {
  display: flex;
  justify-content: flex-end;
  gap: var(--sp-3);
  padding-top: var(--sp-2);
}

@media (max-width: 640px) {
  .settings-panel {
    padding: var(--sp-4);
  }
  .actions .btn {
    flex: 1;
  }
}
</style>
