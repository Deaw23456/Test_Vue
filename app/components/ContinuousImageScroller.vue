<template>
  <div class="scroller">
    <ul class="tag-list scroller__inner" :class="{ 'scroller__inner--reverse': reverse }">
      <li v-for="(image, index) in images" :key="`first-${index}`" class="flex-shrink-0">
        <img :src="image.src" :alt="image.alt" class="h-48 w-48 max-w-none rounded-lg object-cover object-center shadow-md" />
      </li>
      <!-- ส่วนที่ทำซ้ำเพื่อให้การเลื่อนดูต่อเนื่อง -->
      <li v-for="(image, index) in images" :key="`second-${index}`" aria-hidden="true" class="flex-shrink-0">
        <img :src="image.src" :alt="image.alt" class="h-48 w-48 max-w-none rounded-lg object-cover object-center shadow-md" />
      </li>
    </ul>
  </div>
</template>

<script setup lang="ts">
withDefaults(defineProps<{
  images: { src: string; alt: string }[];
  reverse?: boolean;
}>(), {
  reverse: false
});
</script>

<style scoped>
.scroller {
  max-width: 100%;
  overflow: hidden;
  -webkit-mask: linear-gradient(90deg, transparent, white 20%, white 80%, transparent);
  mask: linear-gradient(90deg, transparent, white 20%, white 80%, transparent);
}

.scroller__inner {
  padding-block: 1rem;
  display: flex;
  flex-wrap: nowrap;
  gap: 1rem;
  width: max-content;
  animation: scroll 40s linear infinite;
}

.scroller__inner--reverse {
  animation-direction: reverse;
}

@keyframes scroll {
  from {
    transform: translateX(0);
  }
  to {
    transform: translateX(calc(-50% - 0.5rem)); /* -50% สำหรับเนื้อหาที่ซ้ำ และ -0.5rem สำหรับครึ่งหนึ่งของ gap */
  }
}

.tag-list {
  margin: 0;
  padding-inline: 0;
  list-style: none;
}

</style>