<template>
  <nav class="navbar" :class="{ scrolled: isScrolled }">
    <div class="container navbar-container">
      <a href="#hero" class="logo">
        <span class="logo-text">DevPortfolio</span>
      </a>
      <ul class="nav-links">
        <li><a href="#hero" @click="closeMenu">首页</a></li>
        <li><a href="#skills" @click="closeMenu">技能</a></li>
        <li><a href="#projects" @click="closeMenu">作品</a></li>
        <li><a href="#contact" @click="closeMenu">联系</a></li>
      </ul>
      <button class="menu-toggle" @click="toggleMenu" :class="{ active: isMenuOpen }">
        <span></span>
        <span></span>
        <span></span>
      </button>
    </div>
    <div class="mobile-menu" :class="{ open: isMenuOpen }">
      <ul>
        <li><a href="#hero" @click="closeMenu">首页</a></li>
        <li><a href="#skills" @click="closeMenu">技能</a></li>
        <li><a href="#projects" @click="closeMenu">作品</a></li>
        <li><a href="#contact" @click="closeMenu">联系</a></li>
      </ul>
    </div>
  </nav>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const isScrolled = ref(false)
const isMenuOpen = ref(false)

const handleScroll = () => {
  isScrolled.value = window.scrollY > 50
}

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
}

const closeMenu = () => {
  isMenuOpen.value = false
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<style lang="scss" scoped>
@use '../styles/variables' as *;

.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  padding: 20px 0;
  transition: all $transition-normal;
  background: transparent;

  &.scrolled {
    background: rgba(255, 255, 255, 0.95);
    backdrop-filter: blur(10px);
    box-shadow: $shadow-sm;
    padding: 15px 0;
  }
}

.navbar-container {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  .logo-text {
    font-size: 1.5rem;
    font-weight: 700;
    background: linear-gradient(135deg, $primary-color, $secondary-color);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }
}

.nav-links {
  display: flex;
  list-style: none;
  gap: 40px;

  li {
    a {
      color: $text-primary;
      font-weight: 500;
      transition: color $transition-fast;
      position: relative;

      &::after {
        content: '';
        position: absolute;
        bottom: -5px;
        left: 0;
        width: 0;
        height: 2px;
        background: linear-gradient(135deg, $primary-color, $secondary-color);
        transition: width $transition-normal;
      }

      &:hover {
        color: $primary-color;

        &::after {
          width: 100%;
        }
      }
    }
  }
}

.menu-toggle {
  display: none;
  flex-direction: column;
  gap: 5px;
  padding: 10px;

  span {
    width: 25px;
    height: 3px;
    background: $text-primary;
    border-radius: 2px;
    transition: all $transition-normal;
  }

  &.active {
    span:nth-child(1) {
      transform: rotate(45deg) translate(5px, 5px);
    }
    span:nth-child(2) {
      opacity: 0;
    }
    span:nth-child(3) {
      transform: rotate(-45deg) translate(7px, -6px);
    }
  }
}

.mobile-menu {
  display: none;
  position: fixed;
  top: 70px;
  left: 0;
  right: 0;
  background: white;
  box-shadow: $shadow-md;
  transform: translateY(-100%);
  opacity: 0;
  visibility: hidden;
  transition: all $transition-normal;

  &.open {
    transform: translateY(0);
    opacity: 1;
    visibility: visible;
  }

  ul {
    list-style: none;
    padding: 20px;

    li {
      margin-bottom: 15px;

      a {
        display: block;
        padding: 10px 0;
        color: $text-primary;
        font-weight: 500;
        transition: color $transition-fast;

        &:hover {
          color: $primary-color;
        }
      }
    }
  }
}

@media (max-width: $breakpoint-md) {
  .nav-links {
    display: none;
  }

  .menu-toggle {
    display: flex;
  }

  .mobile-menu {
    display: block;
  }
}
</style>
