<template>
  <section>
    <PageHeader eyebrow="通知" title="紧急通知" description="发布面向家属、员工或全体人员的重要信息。" />

    <article class="panel">
      <h3>{{ editingId ? '编辑通知' : '发布通知' }}</h3>
      <NotificationForm :model="form" :errors="errors" @submit="saveNotification" @clearError="clearFieldError" />
      <div class="form-actions">
        <button v-if="editingId" class="secondary" type="button" @click="cancelEdit">取消编辑</button>
      </div>
      <p v-if="message" :class="['message', messageType]">{{ message }}</p>
    </article>

    <article class="panel">
      <h3>通知列表</h3>
      <EmptyState v-if="notifications.length === 0" />
      <div v-else class="notice-grid">
        <div v-for="item in notifications" :key="item.id" class="notice-card">
          <div class="notice-title">
            <strong>{{ item.title }}</strong>
            <div class="notice-actions">
              <span :class="['badge', item.level]">{{ levelText[item.level] }}</span>
              <button v-if="editingId !== item.id" class="link-btn" type="button" @click="startEdit(item)">编辑</button>
            </div>
          </div>
          <p>{{ item.content }}</p>
          <footer>
            <span>{{ targetText[item.target_group] }}</span>
            <span>{{ item.is_active ? '有效' : '已停用' }}</span>
            <span>{{ formatTime(item.published_at) }}</span>
          </footer>
        </div>
      </div>
    </article>
  </section>
</template>

<script setup>
import { onMounted, reactive, ref } from 'vue'
import EmptyState from '../components/EmptyState.vue'
import NotificationForm from '../components/NotificationForm.vue'
import PageHeader from '../components/PageHeader.vue'
import { notificationsApi } from '../services/notifications'

const notifications = ref([])
const message = ref('')
const messageType = ref('')
const errors = reactive({ title: '', content: '' })
const editingId = ref(null)
const originalSnapshot = ref(null)
const levelText = { info: '普通', warning: '重要', critical: '紧急' }
const targetText = { all: '全部', families: '家属', staff: '员工' }
const initialForm = {
  title: '',
  content: '',
  level: 'warning',
  target_group: 'families',
  is_active: true
}
const form = reactive({ ...initialForm })

onMounted(loadNotifications)

async function loadNotifications() {
  notifications.value = (await notificationsApi.list()).results
}

function startEdit(item) {
  editingId.value = item.id
  originalSnapshot.value = { ...item }
  Object.assign(form, {
    title: item.title,
    content: item.content,
    level: item.level,
    target_group: item.target_group,
    is_active: item.is_active
  })
  errors.title = ''
  errors.content = ''
  message.value = ''
  messageType.value = ''
}

function cancelEdit() {
  editingId.value = null
  originalSnapshot.value = null
  Object.assign(form, initialForm)
  errors.title = ''
  errors.content = ''
  message.value = ''
  messageType.value = ''
}

function restoreOriginal() {
  if (editingId.value && originalSnapshot.value) {
    const idx = notifications.value.findIndex(n => n.id === editingId.value)
    if (idx !== -1) {
      notifications.value[idx] = { ...originalSnapshot.value }
    }
  }
}

function clearFieldError(field) {
  if (errors[field]) {
    errors[field] = ''
  }
  if (messageType.value === 'error' && !errors.title && !errors.content) {
    message.value = ''
    messageType.value = ''
  }
}

function validateForm() {
  errors.title = ''
  errors.content = ''
  let isValid = true

  if (!form.title || form.title.trim() === '') {
    errors.title = '请输入标题'
    isValid = false
  }
  if (!form.content || form.content.trim() === '') {
    errors.content = '请输入内容'
    isValid = false
  }

  return isValid
}

async function saveNotification() {
  message.value = ''
  messageType.value = ''

  if (!validateForm()) {
    message.value = '请修正表单中的错误'
    messageType.value = 'error'
    return
  }

  const payload = {
    title: form.title.trim(),
    content: form.content.trim(),
    level: form.level,
    target_group: form.target_group,
    is_active: form.is_active
  }

  try {
    if (editingId.value) {
      await notificationsApi.update(editingId.value, payload)
      message.value = '通知已更新'
    } else {
      await notificationsApi.create(payload)
      message.value = '通知已发布'
    }
    messageType.value = 'success'
    editingId.value = null
    originalSnapshot.value = null
    Object.assign(form, initialForm)
    errors.title = ''
    errors.content = ''
    await loadNotifications()
  } catch (err) {
    message.value = err.message || (editingId.value ? '更新失败，请重试' : '发布失败，请重试')
    messageType.value = 'error'
    if (editingId.value) {
      restoreOriginal()
    }
  }
}

function formatTime(value) {
  return value ? new Date(value).toLocaleString('zh-CN') : ''
}
</script>
