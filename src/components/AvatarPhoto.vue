<script setup>
import { ref } from 'vue'

// Pra usar sua foto: coloque o arquivo em src/assets/avatar.jpg (ou .png)
// e troque a linha abaixo por:
//   import avatarUrl from '../assets/avatar.jpg'
const avatarUrl = null
const loadError = ref(false)
</script>

<template>
  <div class="avatar">
    <div class="avatar-ring"></div>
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
</template>

<style scoped>
.avatar {
  position: relative;
  width: 260px;
  height: 260px;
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

.avatar-img,
.avatar-placeholder {
  position: relative;
  width: 100%;
  height: 100%;
  border-radius: 50%;
  object-fit: cover;
  border: 4px solid var(--bg);
}

.avatar-placeholder {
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
    width: 180px;
    height: 180px;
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
