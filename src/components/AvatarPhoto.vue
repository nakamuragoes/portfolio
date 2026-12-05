<script setup>
import { ref } from 'vue'
import avatarUrl from '../assets/avatar.webp'

const loadError = ref(false)
</script>

<template>
  <div class="avatar">
    <div class="avatar-ring"></div>
    <div class="avatar-mask">
      <img
        v-if="avatarUrl && !loadError"
        :src="avatarUrl"
        alt="Foto de Anderson Nakamura"
        class="avatar-img"
        @error="loadError = true"
      />
      <div v-else class="avatar-placeholder">
        <span>AN</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.avatar {
  position: relative;
  width: 320px;
  height: 320px;
  flex-shrink: 0;
}

.avatar-ring {
  position: absolute;
  inset: -10px;
  border-radius: 50%;
  background: conic-gradient(
    from 0deg,
    var(--accent),
    transparent 30%,
    transparent 70%,
    var(--accent)
  );
  animation: spin 7s linear infinite;
  opacity: 0.55;
}

.avatar-mask {
  position: relative;
  width: 100%;
  height: 100%;
  border-radius: 50%;
  overflow: hidden;
  border: 4px solid var(--bg);
  background: var(--surface);
}

.avatar-img {
  position: absolute;
  top: 50%;
  left: 50%;
  width: 94%;
  height: 94%;
  transform: translate(-50%, -50%);
  border-radius: 50%;
  object-fit: cover;
  object-position: center 25%;
}

.avatar-placeholder {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(145deg, var(--surface), var(--surface-hover));
  font-family: var(--font-mono);
  font-size: 56px;
  font-weight: 700;
  color: var(--accent);
  letter-spacing: 0.02em;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

@media (max-width: 760px) {
  .avatar {
    width: 220px;
    height: 220px;
  }
  .avatar-placeholder {
    font-size: 40px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .avatar-ring {
    animation: none;
  }
}
</style>
