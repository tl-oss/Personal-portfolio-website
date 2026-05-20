<template>
  <section id="contact" class="contact">
    <div class="container">
      <div class="section-title">
        <h2>联系我</h2>
        <p>有项目想法或合作意向？欢迎随时联系</p>
      </div>
      <div class="contact-wrapper">
        <div class="contact-info">
          <div class="info-item">
            <div class="info-icon">📧</div>
            <div class="info-content">
              <h4>邮箱</h4>
              <p>hello@example.com</p>
            </div>
          </div>
          <div class="info-item">
            <div class="info-icon">📱</div>
            <div class="info-content">
              <h4>电话</h4>
              <p>+86 138 8888 8888</p>
            </div>
          </div>
          <div class="info-item">
            <div class="info-icon">📍</div>
            <div class="info-content">
              <h4>地址</h4>
              <p>中国 · 北京</p>
            </div>
          </div>
          <div class="social-links">
            <a href="#" class="social-link" title="GitHub">
              <svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor">
                <path d="M12 0C5.37 0 0 5.37 0 12c0 5.31 3.435 9.795 8.205 11.385.6.105.825-.255.825-.57 0-.285-.015-1.23-.015-2.235-3.015.555-3.795-.735-4.035-1.41-.135-.345-.72-1.41-1.23-1.695-.42-.225-1.02-.78-.015-.795.945-.015 1.62.87 1.845 1.23 1.08 1.815 2.805 1.305 3.495.99.105-.78.42-1.305.765-1.605-2.67-.3-5.46-1.335-5.46-5.925 0-1.305.465-2.385 1.23-3.225-.12-.3-.54-1.53.12-3.18 0 0 1.005-.315 3.3 1.23.96-.27 1.98-.405 3-.405s2.04.135 3 .405c2.295-1.56 3.3-1.23 3.3-1.23.66 1.65.24 2.88.12 3.18.765.84 1.23 1.905 1.23 3.225 0 4.605-2.805 5.625-5.475 5.925.435.375.81 1.095.81 2.22 0 1.605-.015 2.895-.015 3.3 0 .315.225.69.825.57A12.02 12.02 0 0024 12c0-6.63-5.37-12-12-12z"/>
              </svg>
            </a>
            <a href="#" class="social-link" title="LinkedIn">
              <svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor">
                <path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433c-1.144 0-2.063-.926-2.063-2.065 0-1.138.92-2.063 2.063-2.063 1.14 0 2.064.925 2.064 2.063 0 1.139-.925 2.065-2.064 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/>
              </svg>
            </a>
            <a href="#" class="social-link" title="Twitter">
              <svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor">
                <path d="M23.953 4.57a10 10 0 01-2.825.775 4.958 4.958 0 002.163-2.723c-.951.555-2.005.959-3.127 1.184a4.92 4.92 0 00-8.384 4.482C7.69 8.095 4.067 6.13 1.64 3.162a4.822 4.822 0 00-.666 2.475c0 1.71.87 3.213 2.188 4.096a4.904 4.904 0 01-2.228-.616v.06a4.923 4.923 0 003.946 4.827 4.996 4.996 0 01-2.212.085 4.936 4.936 0 004.604 3.417 9.867 9.867 0 01-6.102 2.105c-.39 0-.779-.023-1.17-.067a13.995 13.995 0 007.557 2.209c9.053 0 13.998-7.496 13.998-13.985 0-.21 0-.42-.015-.63A9.935 9.935 0 0024 4.59z"/>
              </svg>
            </a>
          </div>
        </div>
        <form class="contact-form" @submit.prevent="handleSubmit">
          <div class="form-group">
            <label for="name">姓名</label>
            <input 
              type="text" 
              id="name" 
              v-model="formData.name" 
              :class="{ error: errors.name }"
              placeholder="请输入您的姓名"
            />
            <span v-if="errors.name" class="error-message">{{ errors.name }}</span>
          </div>
          <div class="form-group">
            <label for="email">邮箱</label>
            <input 
              type="email" 
              id="email" 
              v-model="formData.email" 
              :class="{ error: errors.email }"
              placeholder="请输入您的邮箱"
              @blur="validateEmail"
            />
            <span v-if="errors.email" class="error-message">{{ errors.email }}</span>
          </div>
          <div class="form-group">
            <label for="subject">主题</label>
            <input 
              type="text" 
              id="subject" 
              v-model="formData.subject" 
              :class="{ error: errors.subject }"
              placeholder="请输入消息主题"
            />
            <span v-if="errors.subject" class="error-message">{{ errors.subject }}</span>
          </div>
          <div class="form-group">
            <label for="message">消息</label>
            <textarea 
              id="message" 
              v-model="formData.message" 
              :class="{ error: errors.message }"
              rows="5"
              placeholder="请输入您的消息..."
            ></textarea>
            <span v-if="errors.message" class="error-message">{{ errors.message }}</span>
          </div>
          <button type="submit" class="submit-btn" :disabled="isSubmitting">
            <span v-if="!isSubmitting">发送消息</span>
            <span v-else>发送中...</span>
          </button>
          <div v-if="submitSuccess" class="success-message">
            ✅ 消息发送成功！我会尽快回复您。
          </div>
        </form>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, reactive } from 'vue'

const formData = reactive({
  name: '',
  email: '',
  subject: '',
  message: ''
})

const errors = reactive({
  name: '',
  email: '',
  subject: '',
  message: ''
})

const isSubmitting = ref(false)
const submitSuccess = ref(false)

const emailRegex = /^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/

const validateEmail = () => {
  if (!formData.email) {
    errors.email = '请输入邮箱地址'
    return false
  }
  if (!emailRegex.test(formData.email)) {
    errors.email = '请输入有效的邮箱地址'
    return false
  }
  errors.email = ''
  return true
}

const validateForm = () => {
  let isValid = true

  if (!formData.name.trim()) {
    errors.name = '请输入姓名'
    isValid = false
  } else {
    errors.name = ''
  }

  if (!validateEmail()) {
    isValid = false
  }

  if (!formData.subject.trim()) {
    errors.subject = '请输入主题'
    isValid = false
  } else {
    errors.subject = ''
  }

  if (!formData.message.trim()) {
    errors.message = '请输入消息内容'
    isValid = false
  } else {
    errors.message = ''
  }

  return isValid
}

const handleSubmit = async () => {
  if (!validateForm()) return

  isSubmitting.value = true
  submitSuccess.value = false

  await new Promise(resolve => setTimeout(resolve, 1500))

  console.log('Form submitted:', formData)
  
  isSubmitting.value = false
  submitSuccess.value = true

  formData.name = ''
  formData.email = ''
  formData.subject = ''
  formData.message = ''

  setTimeout(() => {
    submitSuccess.value = false
  }, 5000)
}
</script>

<style lang="scss" scoped>
@use '../styles/variables' as *;

.contact {
  background: $bg-light;
}

.contact-wrapper {
  display: grid;
  grid-template-columns: 1fr 1.5fr;
  gap: 60px;
  max-width: 1000px;
  margin: 0 auto;

  @media (max-width: $breakpoint-lg) {
    grid-template-columns: 1fr;
    gap: 40px;
  }
}

.contact-info {
  display: flex;
  flex-direction: column;
  gap: 30px;
}

.info-item {
  display: flex;
  align-items: center;
  gap: 20px;
  padding: 20px;
  background: $bg-white;
  border-radius: 12px;
  box-shadow: $shadow-sm;
  transition: all $transition-fast;

  &:hover {
    transform: translateX(5px);
    box-shadow: $shadow-md;
  }

  .info-icon {
    font-size: 2rem;
  }

  .info-content {
    h4 {
      font-size: 1rem;
      margin-bottom: 4px;
      color: $text-primary;
    }

    p {
      color: $text-secondary;
      font-size: 0.95rem;
    }
  }
}

.social-links {
  display: flex;
  gap: 15px;
  padding-top: 20px;
}

.social-link {
  width: 45px;
  height: 45px;
  border-radius: 50%;
  background: $bg-white;
  display: flex;
  align-items: center;
  justify-content: center;
  color: $text-secondary;
  box-shadow: $shadow-sm;
  transition: all $transition-fast;

  &:hover {
    background: linear-gradient(135deg, $primary-color, $secondary-color);
    color: white;
    transform: translateY(-3px);
    box-shadow: $shadow-md;
  }
}

.contact-form {
  background: $bg-white;
  padding: 40px;
  border-radius: 16px;
  box-shadow: $shadow-md;

  @media (max-width: $breakpoint-md) {
    padding: 24px;
  }
}

.form-group {
  margin-bottom: 24px;

  label {
    display: block;
    margin-bottom: 8px;
    font-weight: 500;
    color: $text-primary;
  }

  input,
  textarea {
    width: 100%;
    padding: 12px 16px;
    border: 2px solid $border-color;
    border-radius: 8px;
    font-size: 1rem;
    font-family: inherit;
    transition: border-color $transition-fast;
    background: $bg-white;

    &:focus {
      outline: none;
      border-color: $primary-color;
    }

    &.error {
      border-color: $error-color;
    }
  }

  textarea {
    resize: vertical;
    min-height: 120px;
  }
}

.error-message {
  display: block;
  margin-top: 6px;
  color: $error-color;
  font-size: 0.875rem;
}

.submit-btn {
  width: 100%;
  padding: 14px 32px;
  background: linear-gradient(135deg, $primary-color, $secondary-color);
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all $transition-normal;

  &:hover:not(:disabled) {
    transform: translateY(-2px);
    box-shadow: $shadow-lg;
  }

  &:disabled {
    opacity: 0.7;
    cursor: not-allowed;
  }
}

.success-message {
  margin-top: 20px;
  padding: 12px;
  background: rgba($success-color, 0.1);
  border: 1px solid $success-color;
  border-radius: 8px;
  color: $success-color;
  text-align: center;
  font-weight: 500;
}
</style>
