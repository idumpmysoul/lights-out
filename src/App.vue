<script setup>
import { ref, onMounted, onUnmounted } from 'vue';

const hasEscaped = ref(false);

// Helper to get random percentage
const getRandomPos = (min, max) => `${Math.floor(Math.random() * (max - min) + min)}%`;

// Initialize with random values immediately
const buttonPosition = ref({
  top: getRandomPos(10, 85),
  left: getRandomPos(10, 85)
});

const hints = ref([
  { text: "Look deeper...", top: getRandomPos(5, 95), left: getRandomPos(5, 95) },
  { text: "The exit isn't here.", top: getRandomPos(5, 95), left: getRandomPos(5, 95) },
  { text: "Keep searching the corners.", top: getRandomPos(5, 95), left: getRandomPos(5, 95) },
  { text: "Almost there?", top: getRandomPos(5, 95), left: getRandomPos(5, 95) },
]);

const randomizeGame = () => {
  buttonPosition.value = {
    top: getRandomPos(10, 85),
    left: getRandomPos(10, 85)
  };
  
  hints.value.forEach(hint => {
    hint.top = getRandomPos(5, 95);
    hint.left = getRandomPos(5, 95);
  });
};

const updateCursor = (e) => {
  const x = e.clientX || (e.touches && e.touches[0].clientX);
  const y = e.clientY || (e.touches && e.touches[0].clientY);
  
  if (x !== undefined && y !== undefined) {
    document.documentElement.style.setProperty('--cursor-x', `${x}px`);
    document.documentElement.style.setProperty('--cursor-y', `${y}px`);
  }
};

const escape = () => {
  hasEscaped.value = true;
};

const reset = () => {
  hasEscaped.value = false;
  randomizeGame();
};

onMounted(() => {
  // Use window listeners for better reliability
  window.addEventListener('mousemove', updateCursor);
  window.addEventListener('touchmove', updateCursor);
  randomizeGame();
});

onUnmounted(() => {
  window.removeEventListener('mousemove', updateCursor);
  window.removeEventListener('touchmove', updateCursor);
});
</script>

<template>
  <div id="app-container" :class="{ 'is-escaped': hasEscaped }">
    <!-- Dark Mode View -->
    <template v-if="!hasEscaped">
      <!-- The visual mask layer that hides everything beneath it -->
      <div class="flashlight-overlay"></div>
      
      <!-- Subtle ring for the light source -->
      <div class="flashlight-outline"></div>

      <div class="game-content">
        <!-- Randomized Hints - Now under the overlay -->
        <div 
          v-for="(hint, index) in hints" 
          :key="index"
          class="hidden-hint" 
          :style="{ top: hint.top, left: hint.left }"
        >
          {{ hint.text }}
        </div>
        
        <div class="instructions">
          <h2 class="main-title">It's cold in here.</h2>
          <p class="sub-title">Find the switch to turn on the lights.</p>
        </div>

        <!-- Randomized Switch - Now under the overlay and styled subtly -->
        <button 
          @click="escape"
          class="hidden-switch"
          :style="{ top: buttonPosition.top, left: buttonPosition.left }"
        >
          The Switch
        </button>
      </div>
    </template>

    <!-- Light Mode View -->
    <div v-else class="escaped-screen">
      <div class="text-center space-y-8">
        <h1 class="reveal-text">Hi, you escaped the dark.</h1>
        <p class="reveal-subtext">Everything is much clearer now, isn't it?</p>
        
        <button @click="reset" class="reset-btn">
          Return to the Shadows
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
#app-container {
  width: 100vw;
  height: 100vh;
  margin: 0;
  padding: 0;
  background-color: #000;
  overflow: hidden;
  font-family: sans-serif;
  transition: background-color 1.2s ease;
}

#app-container.is-escaped {
  background-color: #f9f7f2;
}

/* Flashlight Mechanics */
.flashlight-overlay {
  position: fixed;
  inset: 0;
  background: #000; /* Solid black layer */
  pointer-events: none; /* Allow clicking the button underneath */
  z-index: 50;
  mask-image: radial-gradient(
    circle 130px at var(--cursor-x, 50%) var(--cursor-y, 50%),
    transparent 0%,
    transparent 75%,
    black 100%
  );
  -webkit-mask-image: radial-gradient(
    circle 130px at var(--cursor-x, 50%) var(--cursor-y, 50%),
    transparent 0%,
    transparent 75%,
    black 100%
  );
}

.flashlight-outline {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 51;
  background: radial-gradient(
    circle 130px at var(--cursor-x, 50%) var(--cursor-y, 50%),
    rgba(255, 255, 255, 0) 0%,
    rgba(255, 255, 255, 0) 98%,
    rgba(255, 255, 255, 0.1) 100%,
    rgba(255, 255, 255, 0) 105%
  );
}

/* Dark Mode Elements */
.game-content {
  position: relative;
  width: 100%;
  height: 100%;
  background: #000;
  z-index: 10; /* Lower than the overlay (50) */
}

.instructions {
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  pointer-events: none;
}

.main-title {
  color: #d1d5db;
  font-size: 1.5rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  font-weight: 300;
  margin-bottom: 1rem;
}

.sub-title {
  color: #9ca3af;
  opacity: 0.3;
}

.hidden-hint {
  position: absolute;
  font-size: 0.8rem;
  color: #9ca3af;
  opacity: 0.6;
  white-space: nowrap;
  pointer-events: none;
}

.hidden-switch {
  position: absolute;
  padding: 10px 24px;
  /* Colors are now slightly more ghostly to blend in better when partially lit */
  background: rgba(40, 40, 40, 0.1);
  color: rgba(200, 200, 200, 0.3);
  border: 1px solid rgba(100, 100, 100, 0.2);
  border-radius: 9999px;
  cursor: pointer;
  z-index: 10; /* Lower than overlay so it's hidden by the black mask */
  transition: all 0.4s ease;
  transform: translate(-50%, -50%);
}

.hidden-switch:hover {
  background: #3f3f46;
  color: white;
  border-color: #71717a;
}

/* Light Mode Elements */
.escaped-screen {
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: #f9f7f2;
}

.reveal-text {
  font-size: 3.75rem;
  font-weight: 800;
  color: #1a1a1a;
  letter-spacing: -0.05em;
  animation: slideUp 1s ease forwards;
}

.reveal-subtext {
  font-size: 1.125rem;
  color: #6b7280;
  opacity: 0;
  animation: slideUp 1s ease forwards 0.4s;
}

.reset-btn {
  margin-top: 2rem;
  padding: 12px 32px;
  background: #000;
  color: #fff;
  border-radius: 8px;
  border: none;
  cursor: pointer;
  animation: pulse 2s infinite;
}

@keyframes slideUp {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes pulse {
  0% { transform: scale(1); }
  50% { transform: scale(1.05); }
  100% { transform: scale(1); }
}
</style>
