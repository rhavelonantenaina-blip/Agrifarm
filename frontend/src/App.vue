<script setup lang="ts">
import { useAuth } from './auth/useAuth';
import DashboardPage from './view/dashbordView/DashboardPage.vue';
import RegisterPage from './view/authView /RegisterPage.vue';
import LoginPage from './view/authView /LoginPage.vue';

const {
  mode, utilisateur, message, occupe, deconnecter,
} = useAuth();
</script>

<template>
  <div class="app-root">
    <!-- Dashboard quand connecté -->
    <DashboardPage v-if="utilisateur" />

    <!-- Pages d'authentification quand non connecté -->
    <main v-else class="auth-app">
      <RegisterPage v-if="mode === 'register'" />
      <LoginPage v-else />
    </main>
  </div>
</template>

<style scoped>
.app-root {
  min-height: 100vh;
  width: 100%;
  background: var(--af-cream);
}

.auth-app {
  position: relative;
  isolation: isolate;
  overflow: hidden;
  min-height: 100vh;
  width: 100%;
  background:
    radial-gradient(circle at 12% 10%, rgb(218 188 126 / 0.26), transparent 25rem),
    radial-gradient(circle at 88% 88%, rgb(132 165 177 / 0.22), transparent 27rem),
    linear-gradient(135deg, #f5f1e8 0%, #edf1ee 48%, #e6ebed 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: clamp(16px, 4vw, 56px);
  box-sizing: border-box;
}

.auth-app::before,
.auth-app::after {
  content: '';
  position: absolute;
  inset: -25%;
  pointer-events: none;
  z-index: 0;
}

.auth-app::before {
  opacity: 0.82;
  background:
    linear-gradient(109deg, transparent 25%, rgb(180 232 196 / 0.45) 39%, transparent 51%),
    linear-gradient(73deg, transparent 42%, rgb(21 129 66 / 0.28) 49%, rgb(221 245 228 / 0.38) 53%, transparent 62%),
    linear-gradient(115deg, transparent 62%, rgb(94 189 123 / 0.30) 69%, transparent 77%);
  filter: blur(2px);
  animation: auth-ribbon-flow 16s ease-in-out infinite alternate;
}

.auth-app::after {
  opacity: 0.58;
  background: radial-gradient(ellipse at 50% 48%, transparent 0 27%, rgb(127 206 151 / .18) 28% 30%, transparent 32% 40%, rgb(184 232 198 / .20) 41% 43%, transparent 45%);
  filter: blur(13px);
  animation: auth-ribbon-breathe 12s ease-in-out infinite alternate;
}

.auth-page {
  position: relative;
  z-index: 1;
}

@keyframes auth-ribbon-flow {
  from { transform: translate3d(-2%, -1%, 0) rotate(-2deg) scale(1.02); }
  to { transform: translate3d(3%, 2%, 0) rotate(2deg) scale(1.08); }
}

@keyframes auth-ribbon-breathe {
  from { transform: translate3d(2%, -2%, 0) scale(1); }
  to { transform: translate3d(-2%, 3%, 0) scale(1.1); }
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }

  .auth-app::before,
  .auth-app::after {
    animation: none;
  }
}
</style>
