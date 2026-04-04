<template>
  <div class="page-wrapper">
    <!-- Middle layer: scrolling images background -->
    <div class="scroller-layer">
      <ContinuousImageScroller :images="imageRow1" />
      <ContinuousImageScroller :images="imageRow2" :reverse="true" />
      <ContinuousImageScroller :images="imageRow3" />
    </div>

    <!-- Top layer: Glassmorphism card, fixed center -->
    <div class="glass-overlay">
      <Glassmorphism />
    </div>
  </div>
</template>

<script setup lang="ts">

// รายชื่อรูปภาพทั้งหมดจาก /pic (30 รูป)
const allFileNames = [
  '9307.jpg', '9312.jpg', '9313.jpg', '9315.jpg', '9316.jpg',
  '9317.jpg', '9322.jpg', '9323.jpg', '9325.jpg', 'S__6422532.jpg',
  'S__6422535.jpg', 'S__6422537.jpg', 'S__6422539.jpg', 'S__6422548.jpg', 'S__6422556.jpg',
  'S__6422557.jpg', 'S__6422559.jpg', 'S__6422560.jpg', 'S__6422561.jpg', 'S__6422565.jpg',
  'S__6422566.jpg', 'S__6422567.jpg', 'S__6422568.jpg', 'S__6422569.jpg', 'S__6422570.jpg',
  'S__6422571.jpg', 'S__6422572.jpg', 'S__6422573.jpg', 'S__6422574.jpg', 'S__6422575.jpg',
];

const allImages = allFileNames.map((name, i) => ({
  src: `/pic/${name}`,
  alt: `รูปภาพ ${i + 1}`,
}));

// แบ่งเป็น 3 แถว แถวละ 10 รูป
const imageRow1 = allImages.slice(0, 10);
const imageRow2 = allImages.slice(10, 20);
const imageRow3 = allImages.slice(20, 30);
</script>

<style>
.page-wrapper {
  position: relative;
  width: 100vw;
  height: 100vh;
  overflow: hidden;
  background: linear-gradient(135deg, #84cc16, #4ade80, #6ee7b7, #38bdf8, #3b82f6);
}

.scroller-layer {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 0.5rem;
  z-index: 1;
}

.glass-overlay {
  position: fixed;
  inset: 0;
  z-index: 10;
  display: flex;
  justify-content: center;
  align-items: center;
  pointer-events: none;
}

.glass-overlay > * {
  pointer-events: auto;
}
</style>