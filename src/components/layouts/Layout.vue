<!-- 布局页面 -->
<template>
  <div>
    <header>
      <h1 @click="handleChangeDispay(1)" class="text-gradient smolgram">
        SMOLGRAM
      </h1>
    </header>
    <main>
      <slot></slot>
    </main>
    <footer>
      <small>Created by</small>
      <a
        href="https://blog.csdn.net/m0_47588836?spm=1000.2115.3001.5343"
        target="_blank"
      >
        <img
          alt="pfp"
          src="https://avatars.githubusercontent.com/u/229546515?s=400&u=4822e6a231ce80150ea355b9a1edee59802fdb69&v=4"
        />
        <p>xiyang</p>
        <i class="fa-solid fa-c"></i>
      </a>
    </footer>
  </div>
</template>

<script setup>
const { handleChangeDispay } = defineProps({
  handleChangeDispay: Function,
});
</script>

<style scoped>
header,
footer,
main {
  padding: 1rem;
  width: 100%;
  max-width: 600px;
  margin: 0 auto;
}

.smolgram {
  /* 鼠标悬停时显示小手图标（表示可点击） */
  cursor: pointer;

  /* 禁止文本选中 */
  user-select: none;
  -webkit-user-select: none; /* Safari 浏览器兼容 */

  /* 可选：如果需要完全禁止元素被选中（包括作为焦点元素） */
  pointer-events: auto; /* 确保可以点击（默认值，可省略） */
}

main {
  flex: 1;
}

footer {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  align-items: center;
  padding: 2rem 0;
  padding-bottom: 3rem;
}

footer a {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.3rem;
  padding-right: 0.5rem;
  background: var(--background-muted);
  border-radius: 4rem;
  border: 1px solid transparent;
  transition-duration: 200ms;
  text-decoration: none;
}

footer a:hover {
  border-color: var(--color-link);
}

footer a img {
  max-width: 30px;
  aspect-ratio: 1 / 1;
  border-radius: 100%;
}
</style>
