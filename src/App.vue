<script setup>
import { ref } from 'vue'

const inputUrl = ref('')
const displayUrl = ref('')
const isLoading = ref(false)
const error = ref('')

const testImage = () => {
  if (!inputUrl.value.trim()) return
  error.value = ''
  isLoading.value = true
  displayUrl.value = ''
  setTimeout(() => {
    displayUrl.value = inputUrl.value.trim()
  }, 0)
}

const handleImageLoad = () => {
  isLoading.value = false
}

const handleImageError = () => {
  isLoading.value = false
  error.value = '图片加载失败，请检查 OSS 配置'
}

const presetUrls = [
  {
    name: '示例图片',
    url: 'https://your-bucket.oss-cn-beijing.aliyuncs.com/example.jpg'
  }
]
</script>

<template>
  <div class="container">
    <h1>阿里云 OSS 图片测试</h1>

    <div class="input-group">
      <input
        v-model="inputUrl"
        type="text"
        placeholder="输入 OSS 图片 URL..."
        @keyup.enter="testImage"
      />
      <button @click="testImage" :disabled="!inputUrl || isLoading">
        {{ isLoading ? '加载中...' : '测试图片' }}
      </button>
    </div>

    <div class="preset-list">
      <h3>预设 URL：</h3>
      <button
        v-for="item in presetUrls"
        :key="item.name"
        @click="inputUrl = item.url; testImage()"
        class="preset-btn"
      >
        {{ item.name }}
      </button>
    </div>

    <div v-if="error" class="error">{{ error }}</div>

    <div v-if="displayUrl" class="image-preview">
      <h3>图片预览：</h3>
      <div class="image-container">
        <img :src="displayUrl" alt="OSS 图片" @load="handleImageLoad" @error="handleImageError" />
      </div>
      <p class="url-display">{{ displayUrl }}</p>
    </div>
  </div>
</template>

<style scoped>
.container {
  max-width: 800px;
  margin: 0 auto;
  padding: 40px 20px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
}

h1 {
  text-align: center;
  color: #333;
  margin-bottom: 40px;
}

.input-group {
  display: flex;
  gap: 10px;
  margin-bottom: 30px;
}

input {
  flex: 1;
  padding: 12px 16px;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  font-size: 16px;
  transition: border-color 0.2s;
}

input:focus {
  outline: none;
  border-color: #1890ff;
}

button {
  padding: 12px 24px;
  background: #1890ff;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  cursor: pointer;
  transition: background 0.2s;
}

button:hover:not(:disabled) {
  background: #40a9ff;
}

button:disabled {
  background: #ccc;
  cursor: not-allowed;
}

.preset-list {
  margin-bottom: 30px;
}

.preset-list h3 {
  margin-bottom: 10px;
  color: #666;
}

.preset-btn {
  background: #f0f0f0;
  color: #333;
  margin-right: 10px;
  margin-bottom: 10px;
}

.preset-btn:hover {
  background: #e6e6e6;
}

.error {
  padding: 12px 16px;
  background: #fff2f0;
  border: 1px solid #ffccc7;
  border-radius: 8px;
  color: #ff4d4f;
  margin-bottom: 20px;
}

.image-preview {
  margin-top: 30px;
}

.image-preview h3 {
  color: #666;
  margin-bottom: 16px;
}

.image-container {
  background: #f5f5f5;
  border-radius: 8px;
  padding: 20px;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 200px;
}

.image-container img {
  max-width: 100%;
  max-height: 500px;
  border-radius: 4px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.url-display {
  margin-top: 12px;
  padding: 12px;
  background: #fafafa;
  border-radius: 4px;
  font-family: monospace;
  font-size: 14px;
  color: #666;
  word-break: break-all;
}
</style>
