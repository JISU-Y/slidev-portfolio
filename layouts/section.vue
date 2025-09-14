<template>
  <div class="slidev-layout-container">
    <div class="white-container">
      <!-- 섹션 타이틀 칩 -->
      <div class="section-chip">
        {{ $props.sectionTitle || "Section Title" }}
      </div>

      <slot />
    </div>
  </div>
</template>

<script setup>
defineProps({
  sectionTitle: {
    type: String,
    required: true,
  },
});
</script>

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
  padding: 89px 24px 0 24px;
  flex: 1;
  overflow: hidden;
}

.section-chip {
  position: absolute;
  top: 64px;
  left: 12px;
  background: #ecf5ba;
  color: #1a1a1a;
  border: 1px solid #000000;
  padding: 12px 32px;
  border-radius: 60px;
  font-size: 16px;
  font-weight: 600;
}
</style>
