<script setup>
import { ref, computed } from 'vue'

/** 点击头像切换快速旋转动画 */
const fastRotate = ref(false)
const toggleRotate = () => { fastRotate.value = !fastRotate.value }

/** Android 设备降级使用 PNG，其他设备使用 AVIF */
const isAndroid = computed(() => /android/i.test(navigator.userAgent))
const avatarSrc = computed(() =>
  isAndroid.value
    ? '/img/icon/b_dcef4528cbdf6848de70205b85a6456a.png'
    : '/img/icon/b_dcef4528cbdf6848de70205b85a6456a.avif',
)
</script>

<template>
  <div class="main-img">
    <img
      id="logo-img"
      :src="avatarSrc"
      :class="{ 'fast-rotate': fastRotate }"
      @click="toggleRotate"
      alt="avatar"
    />
    <div class="img-title">
      <span class="img-title-big" id="logo-text-1">kennyz</span>
      <span class="img-text" id="logo-text-2">.cn</span>
    </div>
  </div>
</template>
