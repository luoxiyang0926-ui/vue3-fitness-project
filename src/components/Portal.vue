<!-- 这里相当于自己写了一个自定义组件用于实现弹框功能 -->
<template>
  <Teleport to="#portal">
    <div class="portal-container">
      <!-- 上面这个div就是遮罩层 -->
      <div role="button" tabindex="0" @click="handleCloseModal" class="portal-underlay"></div>
      <!-- 显示主体内容 -->
      <div class="portal-content">
        <slot />
      </div>
    </div>
  </Teleport>
</template>

<script setup>
const {handleCloseModal} = defineProps({
  handleCloseModal:Function
});
</script>

<style scoped>
.portal-container {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  z-index: 1001;
}

.portal-underlay {
  position: absolute;
  /*绝对定位中使用inset：0 并使其充满整个父容器，同时设置背景色
  inset:0等同于同时设置 top: 0; right: 0; bottom: 0; left: 0;*/
  inset: 0;
  background: var(--background-primary);
  opacity: 0.7;
  z-index: 999;
  border: none;
  padding: none;
}
.portal-content {
  position: absolute;
  z-index: 1000;
  /*居中*/
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 600px;
  max-width: 90vw;
  max-height: 80vh;
  display: grid;
  place-items: center;
  background: var(--background-primary);
  border-radius: var(--border-radius-small);
  padding: 1rem;
  border: 1px solid var(--background-muted);
}
</style>
