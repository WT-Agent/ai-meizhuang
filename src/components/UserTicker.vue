<template>
  <div class="glass-card ticker-card">
    <div class="ticker-wrapper">
      <div v-for="(item, index) in tickerItems" :key="index" class="ticker-item">
        <span>{{ item.text }}</span>
        <span style="color: var(--success-color); font-weight: bold;">[生成完成]</span>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const tickerItems = ref([
  {
    "text": "用户 136****5520 完成了敏感肌退红修护护肤清单生成"
  },
  {
    "text": "用户 188****1109 生成了冷夏型人早秋优雅穿搭色彩方案"
  },
  {
    "text": "用户 131****9988 完成了早八人 10 分钟快速伪素颜妆容手法"
  },
  {
    "text": "用户 153****4410 生成了婚礼伴娘轻熟温柔粉棕眼妆搭配"
  },
  {
    "text": "用户 177****2233 取得了高性价比平价美妆红榜单品推荐"
  }
]);
</script>
