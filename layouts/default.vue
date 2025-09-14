<template>
  <div class="slidev-layout-container">
    <!-- 메인 흰색 컨테이너 -->
    <div class="white-container">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.slidev-layout-container {
  width: 100vw;
  width: 100dvw;
  width: 100%;
  height: 100vh;
  background-color: #ebebeb;
  padding: 0;
  margin: 0;
  position: relative;
  display: flex;
  flex-direction: column;
}

.white-container {
  background: white;
  border-radius: 35px 35px 0 0;
  border: 1px solid #000000;
  margin: 24px 32px 0 32px;
  padding: 60px 40px 40px 40px;
  flex: 1;
  overflow: hidden;
}
</style>
