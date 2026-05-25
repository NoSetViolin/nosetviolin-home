<script setup>
/** 网站链接卡片（双行布局） */
const cardRows = [
  [
    { id: '1', icon: 'fa-solid fa-music', name: '音乐解锁', url: '/UnlockMusic/' },
    { id: '2', icon: 'fa-solid fa-cloud', name: 'TS指南', url: '/ts-guide/' },
    { id: '3', icon: 'fa-solid fa-compass', name: '在线换肤', url: 'http://kennyz.cn:32200/' },
  ],
  [
    { id: '4', icon: 'fa-solid fa-compass', name: '点阵图转换', url: '/I2B/' },
    { id: '5', icon: 'fa-solid fa-book-bookmark', name: 'MC皮肤站', url: 'https://mskin.kennyz.cn:11444' },
    { id: '6', icon: 'fa-solid fa-flask', name: '直连TS', url: 'ts3server://alecapu.top?port=9987' },
  ],
]
</script>

<template>
  <div v-for="(row, ri) in cardRows" :key="ri" class="row" :style="ri > 0 ? 'margin-top: 1.5rem;' : ''">
    <div v-for="(card, ci) in row" :key="card.id" class="col" :class="{ '2': ci === 1 }">
      <a :id="`link-url-${card.id}`" :href="card.url" target="_blank">
        <div class="link-card cards">
          <i :class="card.icon" :id="`link-icon-${card.id}`"></i>
          <span class="link-name" :id="`link-name-${card.id}`">{{ card.name }}</span>
        </div>
      </a>
    </div>
  </div>
</template>
