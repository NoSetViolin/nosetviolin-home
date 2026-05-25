<script setup>
/** 社交平台链接配置 */
const links = [
  { id: 'github', icon: 'fa-brands fa-github', url: 'https://github.com/NoSetViolin' },
  { id: 'qq', icon: 'fa-brands fa-qq', url: 'https://qm.qq.com/q/zNH3nJ7c7C' },
  { id: 'email', icon: 'fa-solid fa-envelope', url: 'mailto:nsv@kennyz.cn' },
  { id: 'bilibili', icon: 'fa-brands fa-bilibili', url: 'https://space.bilibili.com/1252667569' },
  { id: 'telegram', icon: 'fa-brands fa-telegram', url: 'https://t.me/nosetviolin' },
]
</script>

<template>
  <!-- 社交链接图标行 -->
  <div class="social" id="social">
    <a v-for="link in links" :key="link.id" :href="link.url" class="link" :id="link.id" target="_blank">
      <i :class="link.icon"></i>
    </a>
  </div>
</template>
