<template>
  <!-- 渐变型轮播图 -->
  <swiper-container
    ref="fadeChangeSwiper"
    :init="false"
    :loop="true"
    :keyboard="false"
    :mousewheel="false"
    :allowTouchMove="false"
    :autoplay-delay="5000"
    :speed="1600"
    effect="creative"
    :creative-effect="creativeEffect"
    class="position-relative">
    <slot />
  </swiper-container>
</template>
<script lang="ts" setup>
  import type { SwiperContainer } from "swiper/element";
  import { onUnmounted, ref } from "vue";

  const fadeChangeSwiper = ref<SwiperContainer>();

  // 自定义元素只识别 kebab-case 属性，对象参数需序列化后传入，否则 creativeEffect 不生效，首屏多张轮播会叠字
  const creativeEffect = JSON.stringify({
    prev: { opacity: 0 },
    next: { opacity: 0, scale: 1.3 },
  });

  // 暴露实例,在需要的时候实例化.若在内层实例化则可能过早
  defineExpose({ swiperContainer: fadeChangeSwiper });
  /* onMounted(() => {
    fadeChangeSwiper.value?.initialize();
  }); */

  onUnmounted(() => {
    fadeChangeSwiper.value?.swiper.destroy();
    fadeChangeSwiper.value = undefined;
  });
</script>
<style lang="scss" scoped>
  .swiper-liner {
    -webkit-transition-timing-function: linear; /*之前是ease-out*/
    -moz-transition-timing-function: linear;
    -ms-transition-timing-function: linear;
    -o-transition-timing-function: linear;
    transition-timing-function: linear;
  }
</style>
