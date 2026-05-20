<template>
  <section id="hero" class="hero">
    <div class="hero-bg">
      <div class="floating-shape shape-1"></div>
      <div class="floating-shape shape-2"></div>
      <div class="floating-shape shape-3"></div>
    </div>
    <div class="container hero-content">
      <div class="avatar-wrapper">
        <div class="avatar">
          <img src="https://api.dicebear.com/7.x/avataaars/svg?seed=developer" alt="头像" />
        </div>
        <div class="avatar-ring"></div>
      </div>
      <h1 class="hero-title">
        你好，我是 <span class="highlight">张开发</span>
      </h1>
      <p class="hero-subtitle">
        全栈开发工程师 | 热爱创造优雅的用户体验
      </p>
      <p class="hero-description">
        专注于 Web 开发领域 5 年，擅长 Vue、React、Node.js 等技术栈。
        热衷于用代码解决实际问题，创造有价值的产品。
      </p>
      <div class="hero-actions">
        <a href="#projects" class="btn btn-primary">查看作品</a>
        <a href="#contact" class="btn btn-outline">联系我</a>
      </div>
      <div class="scroll-indicator">
        <span></span>
      </div>
    </div>
  </section>
</template>

<script setup>
</script>

<style lang="scss" scoped>
@use '../styles/variables' as *;

.hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  overflow: hidden;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.hero-bg {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  overflow: hidden;
}

.floating-shape {
  position: absolute;
  border-radius: 50%;
  opacity: 0.1;
  animation: float 6s ease-in-out infinite;

  &.shape-1 {
    width: 300px;
    height: 300px;
    background: white;
    top: 10%;
    left: 10%;
    animation-delay: 0s;
  }

  &.shape-2 {
    width: 200px;
    height: 200px;
    background: white;
    top: 60%;
    right: 15%;
    animation-delay: 2s;
  }

  &.shape-3 {
    width: 150px;
    height: 150px;
    background: white;
    bottom: 20%;
    left: 20%;
    animation-delay: 4s;
  }
}

@keyframes float {
  0%, 100% {
    transform: translateY(0) rotate(0deg);
  }
  50% {
    transform: translateY(-20px) rotate(180deg);
  }
}

.hero-content {
  text-align: center;
  color: white;
  position: relative;
  z-index: 1;
  padding-top: 80px;
}

.avatar-wrapper {
  position: relative;
  display: inline-block;
  margin-bottom: 40px;

  .avatar {
    width: 180px;
    height: 180px;
    border-radius: 50%;
    overflow: hidden;
    border: 5px solid rgba(255, 255, 255, 0.3);
    box-shadow: 0 20px 40px rgba(0, 0, 0, 0.2);
    background: white;

    img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }
  }

  .avatar-ring {
    position: absolute;
    top: -10px;
    left: -10px;
    right: -10px;
    bottom: -10px;
    border: 2px dashed rgba(255, 255, 255, 0.5);
    border-radius: 50%;
    animation: spin 20s linear infinite;
  }
}

@keyframes spin {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

.hero-title {
  font-size: 3.5rem;
  margin-bottom: 20px;
  color: white;
  font-weight: 700;

  .highlight {
    background: linear-gradient(135deg, #ffecd2, #fcb69f);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }
}

.hero-subtitle {
  font-size: 1.5rem;
  margin-bottom: 24px;
  opacity: 0.9;
  font-weight: 300;
}

.hero-description {
  font-size: 1.1rem;
  max-width: 600px;
  margin: 0 auto 40px;
  opacity: 0.85;
  line-height: 1.8;
}

.hero-actions {
  display: flex;
  gap: 20px;
  justify-content: center;
  flex-wrap: wrap;
}

.btn {
  padding: 14px 32px;
  border-radius: 50px;
  font-weight: 600;
  font-size: 1rem;
  transition: all $transition-normal;
  display: inline-block;

  &.btn-primary {
    background: white;
    color: $primary-color;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);

    &:hover {
      transform: translateY(-3px);
      box-shadow: 0 15px 40px rgba(0, 0, 0, 0.3);
    }
  }

  &.btn-outline {
    border: 2px solid white;
    color: white;

    &:hover {
      background: white;
      color: $primary-color;
      transform: translateY(-3px);
    }
  }
}

.scroll-indicator {
  position: absolute;
  bottom: 40px;
  left: 50%;
  transform: translateX(-50%);

  span {
    display: block;
    width: 25px;
    height: 40px;
    border: 2px solid white;
    border-radius: 15px;
    position: relative;

    &::before {
      content: '';
      position: absolute;
      top: 8px;
      left: 50%;
      transform: translateX(-50%);
      width: 4px;
      height: 8px;
      background: white;
      border-radius: 2px;
      animation: scrollDown 2s ease-in-out infinite;
    }
  }
}

@keyframes scrollDown {
  0% {
    opacity: 1;
    transform: translateX(-50%) translateY(0);
  }
  100% {
    opacity: 0;
    transform: translateX(-50%) translateY(15px);
  }
}

@media (max-width: $breakpoint-md) {
  .hero-title {
    font-size: 2.2rem;
  }

  .hero-subtitle {
    font-size: 1.2rem;
  }

  .avatar-wrapper .avatar {
    width: 140px;
    height: 140px;
  }
}
</style>
