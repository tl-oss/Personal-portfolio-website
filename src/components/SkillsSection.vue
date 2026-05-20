<template>
  <section id="skills" class="skills">
    <div class="container">
      <div class="section-title">
        <h2>技能专长</h2>
        <p>多年开发经验积累的技术栈</p>
      </div>
      <div class="skills-grid">
        <div class="skill-category">
          <h3 class="category-title">前端开发</h3>
          <div class="skills-list">
            <div v-for="skill in frontendSkills" :key="skill.name" class="skill-item">
              <div class="skill-header">
                <span class="skill-name">{{ skill.name }}</span>
                <span class="skill-level">{{ skill.level }}%</span>
              </div>
              <div class="skill-bar">
                <div class="skill-progress" :style="{ width: skill.level + '%' }"></div>
              </div>
            </div>
          </div>
        </div>
        <div class="skill-category">
          <h3 class="category-title">后端开发</h3>
          <div class="skills-list">
            <div v-for="skill in backendSkills" :key="skill.name" class="skill-item">
              <div class="skill-header">
                <span class="skill-name">{{ skill.name }}</span>
                <span class="skill-level">{{ skill.level }}%</span>
              </div>
              <div class="skill-bar">
                <div class="skill-progress" :style="{ width: skill.level + '%' }"></div>
              </div>
            </div>
          </div>
        </div>
        <div class="skill-category">
          <h3 class="category-title">开发工具</h3>
          <div class="tool-cards">
            <div v-for="tool in devTools" :key="tool.name" class="tool-card">
              <div class="tool-icon">{{ tool.icon }}</div>
              <span class="tool-name">{{ tool.name }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const frontendSkills = [
  { name: 'Vue.js', level: 95 },
  { name: 'React', level: 85 },
  { name: 'TypeScript', level: 88 },
  { name: 'HTML5 / CSS3', level: 92 },
  { name: 'SCSS / Less', level: 85 }
]

const backendSkills = [
  { name: 'Node.js', level: 85 },
  { name: 'Python', level: 75 },
  { name: 'MySQL / MongoDB', level: 80 },
  { name: 'RESTful API', level: 88 },
  { name: 'Docker', level: 70 }
]

const devTools = [
  { name: 'Git', icon: '📦' },
  { name: 'VS Code', icon: '💻' },
  { name: 'Figma', icon: '🎨' },
  { name: 'Webpack', icon: '⚡' },
  { name: 'Vite', icon: '🚀' },
  { name: 'Jest', icon: '🧪' }
]
</script>

<style lang="scss" scoped>
@use '../styles/variables' as *;

.skills {
  background: $bg-light;
}

.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 40px;
}

.skill-category {
  background: $bg-white;
  padding: 30px;
  border-radius: 16px;
  box-shadow: $shadow-md;
  transition: transform $transition-normal, box-shadow $transition-normal;

  &:hover {
    transform: translateY(-5px);
    box-shadow: $shadow-xl;
  }
}

.category-title {
  font-size: 1.3rem;
  margin-bottom: 24px;
  color: $text-primary;
  position: relative;
  padding-left: 15px;

  &::before {
    content: '';
    position: absolute;
    left: 0;
    top: 50%;
    transform: translateY(-50%);
    width: 4px;
    height: 24px;
    background: linear-gradient(135deg, $primary-color, $secondary-color);
    border-radius: 2px;
  }
}

.skills-list {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.skill-item {
  .skill-header {
    display: flex;
    justify-content: space-between;
    margin-bottom: 8px;
  }

  .skill-name {
    font-weight: 500;
    color: $text-primary;
  }

  .skill-level {
    font-weight: 600;
    color: $primary-color;
  }

  .skill-bar {
    height: 8px;
    background: $border-color;
    border-radius: 4px;
    overflow: hidden;
  }

  .skill-progress {
    height: 100%;
    background: linear-gradient(90deg, $primary-color, $secondary-color);
    border-radius: 4px;
    transition: width 1s ease-out;
  }
}

.tool-cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 15px;
}

.tool-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 20px 10px;
  background: $bg-light;
  border-radius: 12px;
  transition: all $transition-fast;

  &:hover {
    background: linear-gradient(135deg, rgba($primary-color, 0.1), rgba($secondary-color, 0.1));
    transform: scale(1.05);
  }

  .tool-icon {
    font-size: 2rem;
    margin-bottom: 8px;
  }

  .tool-name {
    font-size: 0.9rem;
    color: $text-secondary;
    font-weight: 500;
  }
}

@media (max-width: $breakpoint-md) {
  .skills-grid {
    grid-template-columns: 1fr;
    gap: 24px;
  }

  .skill-category {
    padding: 24px 20px;
  }

  .tool-cards {
    grid-template-columns: repeat(3, 1fr);
  }
}
</style>
