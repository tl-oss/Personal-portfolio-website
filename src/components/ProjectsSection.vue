<template>
  <section id="projects" class="projects">
    <div class="container">
      <div class="section-title">
        <h2>精选作品</h2>
        <p>展示我参与开发的部分项目</p>
      </div>
      <div class="projects-grid">
        <div v-for="project in projects" :key="project.id" class="project-card">
          <div class="project-image">
            <img :src="project.image" :alt="project.title" />
            <div class="project-overlay">
              <div class="project-links">
                <a href="#" class="project-link" title="查看项目">
                  <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"/>
                    <path d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"/>
                  </svg>
                </a>
                <a href="#" class="project-link" title="源代码">
                  <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <polyline points="16 18 22 12 16 6"/>
                    <polyline points="8 6 2 12 8 18"/>
                  </svg>
                </a>
              </div>
            </div>
          </div>
          <div class="project-content">
            <h3 class="project-title">{{ project.title }}</h3>
            <p class="project-description">{{ project.description }}</p>
            <div class="project-tags">
              <span v-for="tag in project.tags" :key="tag" class="tag">{{ tag }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const getProjectImage = (id, icon, color1, color2) => {
  const svg = `
    <svg xmlns="http://www.w3.org/2000/svg" width="600" height="400" viewBox="0 0 600 400">
      <defs>
        <linearGradient id="grad${id}" x1="0%" y1="0%" x2="100%" y2="100%">
          <stop offset="0%" style="stop-color:${color1};stop-opacity:1" />
          <stop offset="100%" style="stop-color:${color2};stop-opacity:1" />
        </linearGradient>
      </defs>
      <rect width="600" height="400" fill="url(#grad${id})"/>
      <circle cx="500" cy="80" r="60" fill="rgba(255,255,255,0.1)"/>
      <circle cx="100" cy="320" r="80" fill="rgba(255,255,255,0.1)"/>
      <text x="300" y="220" text-anchor="middle" font-size="80" fill="rgba(255,255,255,0.9)">${icon}</text>
    </svg>
  `
  return `data:image/svg+xml;base64,${btoa(unescape(encodeURIComponent(svg)))}`
}

const projects = [
  {
    id: 1,
    title: '电商管理后台',
    description: '基于 Vue 3 + Element Plus 构建的企业级电商管理系统，包含商品管理、订单处理、数据分析等功能。',
    image: getProjectImage(1, '🛒', '#667eea', '#764ba2'),
    tags: ['Vue 3', 'TypeScript', 'Element Plus', 'Pinia']
  },
  {
    id: 2,
    title: '社交媒体应用',
    description: '全栈社交平台，支持实时聊天、动态发布、好友系统等功能，采用微服务架构。',
    image: getProjectImage(2, '💬', '#f093fb', '#f5576c'),
    tags: ['React', 'Node.js', 'MongoDB', 'Socket.io']
  },
  {
    id: 3,
    title: '在线学习平台',
    description: '支持视频课程、在线测验、学习进度追踪的教育平台，集成支付系统。',
    image: getProjectImage(3, '📚', '#4facfe', '#00f2fe'),
    tags: ['Vue 3', 'Node.js', 'MySQL', 'Redis']
  },
  {
    id: 4,
    title: '数据可视化大屏',
    description: '企业级数据可视化解决方案，支持多种图表类型和实时数据更新。',
    image: getProjectImage(4, '📊', '#43e97b', '#38f9d7'),
    tags: ['Vue 3', 'ECharts', 'WebSocket', 'D3.js']
  },
  {
    id: 5,
    title: '移动电商 App',
    description: '跨平台移动电商应用，支持商品浏览、购物车、在线支付等完整购物流程。',
    image: getProjectImage(5, '📱', '#fa709a', '#fee140'),
    tags: ['React Native', 'Redux', 'Node.js']
  },
  {
    id: 6,
    title: '企业官网 CMS',
    description: '可定制化的企业官网内容管理系统，支持多语言、SEO 优化。',
    image: getProjectImage(6, '🏢', '#a8edea', '#fed6e3'),
    tags: ['Next.js', 'Tailwind CSS', 'Prisma', 'PostgreSQL']
  }
]
</script>

<style lang="scss" scoped>
@use '../styles/variables' as *;

.projects {
  background: $bg-white;
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
  gap: 30px;
}

.project-card {
  background: $bg-white;
  border-radius: 16px;
  overflow: hidden;
  box-shadow: $shadow-md;
  transition: all $transition-normal;

  &:hover {
    transform: translateY(-8px);
    box-shadow: $shadow-xl;
  }
}

.project-image {
  position: relative;
  overflow: hidden;
  aspect-ratio: 16/10;

  img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform $transition-slow;
  }

  .project-overlay {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: rgba(99, 102, 241, 0.9);
    display: flex;
    align-items: center;
    justify-content: center;
    opacity: 0;
    transition: opacity $transition-normal;
  }

  &:hover {
    img {
      transform: scale(1.1);
    }

    .project-overlay {
      opacity: 1;
    }
  }
}

.project-links {
  display: flex;
  gap: 20px;
}

.project-link {
  width: 50px;
  height: 50px;
  border-radius: 50%;
  background: white;
  display: flex;
  align-items: center;
  justify-content: center;
  color: $primary-color;
  transition: all $transition-fast;

  &:hover {
    transform: scale(1.1);
    color: $secondary-color;
  }
}

.project-content {
  padding: 24px;
}

.project-title {
  font-size: 1.25rem;
  margin-bottom: 12px;
  color: $text-primary;
}

.project-description {
  color: $text-secondary;
  font-size: 0.95rem;
  line-height: 1.6;
  margin-bottom: 16px;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.project-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.tag {
  padding: 4px 12px;
  background: $bg-light;
  border-radius: 20px;
  font-size: 0.8rem;
  color: $primary-color;
  font-weight: 500;
}

@media (max-width: $breakpoint-md) {
  .projects-grid {
    grid-template-columns: 1fr;
    gap: 24px;
  }

  .project-content {
    padding: 20px;
  }
}
</style>
