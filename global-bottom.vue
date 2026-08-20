<script setup lang="ts">
import { computed } from 'vue'
import { useNav } from '@slidev/client'

const { currentPage, total, currentFrontmatter } = useNav()

// สไลด์ปก (หน้า 1) ไม่มี footer/เลขหน้า — brief ข้อ 2
const isCover = computed(() => currentPage.value === 1)
// พื้น navy อยู่แล้ว (layout: section) ต้องสลับโลโก้/สีตัวอักษรให้อ่านออก — brief ข้อ 3
const isSection = computed(() => currentFrontmatter.value?.layout === 'section')
</script>

<template>
  <div v-if="!isCover" class="sit-footer" :class="{ 'sit-footer-section': isSection }">
    <div class="sit-footer-left">
      <img
        v-if="isSection"
        src="/sit-mark-dark.svg"
        alt=""
        class="sit-footer-logo"
      >
      <img
        v-else
        src="/sit-mark-light.svg"
        alt=""
        class="sit-footer-logo"
      >
      <span class="sit-footer-title">การใช้งาน LEB2</span>
    </div>
    <div class="sit-footer-page">{{ currentPage }} / {{ total }}</div>
  </div>
</template>
