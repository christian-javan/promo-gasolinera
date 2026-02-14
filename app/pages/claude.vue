<template>
  <div class="chevron-benefit">
    <!-- Background with blur effect -->
    <div class="background-overlay"></div>
    
    <!-- Main content -->
    <div class="content-wrapper">
      <!-- Golden Ribbon -->
      <div class="ribbon">
        <span>CLIENTE SUSCRITO</span>
      </div>

      <!-- Logo Placeholder -->
      <div class="logo-container">
        <div class="logo-placeholder">
          <div class="chevron-shape"></div>
        </div>
      </div>

      <!-- Title -->
      <h2 class="title">LITROS ADICIONALES POR LITRO</h2>
      <p class="subtitle">EXCLUSIVO</p>

      <!-- Main benefit value -->
      <div class="benefit-value">+0.742</div>
      <p class="benefit-label">LITROS ADICIONALES</p>

      <!-- CTA Button -->
      <button class="freeze-button" @click="handleFreeze">
        CONGELAR BENEFICIO
      </button>
    </div>

    <!-- Decorative grid lines -->
    <div class="grid-lines"></div>
  </div>
</template>

<script setup lang="ts">
const handleFreeze = () => {
  console.log('Beneficio congelado');
  // Add your logic here
};
</script>

<style scoped>
.chevron-benefit {
  position: relative;
  width: 100%;
  min-height: 100vh;
  background: linear-gradient(135deg, #0a1628 0%, #0d2847 50%, #0a1f3d 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
}

.background-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: 
    radial-gradient(circle at 50% 20%, rgba(0, 200, 255, 0.1) 0%, transparent 50%),
    radial-gradient(circle at 80% 80%, rgba(0, 255, 150, 0.08) 0%, transparent 50%);
  pointer-events: none;
}

.content-wrapper {
  position: relative;
  z-index: 10;
  text-align: center;
  padding: 4rem 2rem;
  max-width: 800px;
}

/* Golden Ribbon */
.ribbon {
  position: relative;
  display: inline-block;
  margin-bottom: 3rem;
  padding: 0.75rem 3rem;
  background: linear-gradient(135deg, #d4af37 0%, #f4d03f 25%, #d4af37 50%, #f4d03f 75%, #d4af37 100%);
  background-size: 200% 100%;
  animation: shimmer 3s linear infinite;
  color: #1a1a1a;
  font-weight: 800;
  font-size: 1.1rem;
  letter-spacing: 2px;
  text-transform: uppercase;
  box-shadow: 
    0 4px 15px rgba(212, 175, 55, 0.4),
    inset 0 1px 0 rgba(255, 255, 255, 0.3),
    inset 0 -1px 0 rgba(0, 0, 0, 0.2);
  clip-path: polygon(
    10% 0%, 90% 0%, 100% 50%, 90% 100%, 10% 100%, 0% 50%
  );
}

.ribbon::before,
.ribbon::after {
  content: '';
  position: absolute;
  top: 0;
  width: 0;
  height: 0;
  border-style: solid;
}

@keyframes shimmer {
  0% {
    background-position: 0% 0%;
  }
  100% {
    background-position: 200% 0%;
  }
}

/* Logo */
.logo-container {
  margin-bottom: 2rem;
}

.logo-placeholder {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 120px;
  height: 120px;
  background: linear-gradient(135deg, #1e5a9e 0%, #e31e24 100%);
  border-radius: 50%;
  box-shadow: 
    0 0 30px rgba(30, 90, 158, 0.5),
    0 0 50px rgba(227, 30, 36, 0.3);
  border: 3px solid rgba(255, 255, 255, 0.2);
}

.chevron-shape {
  width: 60px;
  height: 60px;
  background: white;
  clip-path: polygon(50% 0%, 100% 35%, 75% 35%, 75% 100%, 25% 100%, 25% 35%, 0% 35%);
}

/* Titles */
.title {
  font-size: 1.8rem;
  font-weight: 700;
  color: #ffffff;
  margin: 0 0 0.5rem 0;
  letter-spacing: 2px;
  text-transform: uppercase;
  text-shadow: 0 2px 10px rgba(0, 0, 0, 0.5);
}

.subtitle {
  font-size: 1.2rem;
  font-weight: 600;
  color: #fbbf24;
  margin: 0 0 2rem 0;
  letter-spacing: 3px;
  text-transform: uppercase;
  text-shadow: 0 0 10px rgba(251, 191, 36, 0.5);
}

/* Benefit Value - Green Glow */
.benefit-value {
  font-size: 6rem;
  font-weight: 900;
  color: #10b981;
  margin: 2rem 0 1rem 0;
  text-shadow: 
    0 0 20px rgba(16, 185, 129, 0.8),
    0 0 40px rgba(16, 185, 129, 0.6),
    0 0 60px rgba(16, 185, 129, 0.4),
    0 0 80px rgba(16, 185, 129, 0.2);
  letter-spacing: -2px;
  animation: pulse-glow 2s ease-in-out infinite;
  filter: brightness(1.2);
}

@keyframes pulse-glow {
  0%, 100% {
    text-shadow: 
      0 0 20px rgba(16, 185, 129, 0.8),
      0 0 40px rgba(16, 185, 129, 0.6),
      0 0 60px rgba(16, 185, 129, 0.4),
      0 0 80px rgba(16, 185, 129, 0.2);
  }
  50% {
    text-shadow: 
      0 0 30px rgba(16, 185, 129, 1),
      0 0 50px rgba(16, 185, 129, 0.8),
      0 0 70px rgba(16, 185, 129, 0.6),
      0 0 90px rgba(16, 185, 129, 0.4);
  }
}

.benefit-label {
  font-size: 1.1rem;
  font-weight: 600;
  color: #d1d5db;
  margin: 0 0 3rem 0;
  letter-spacing: 2px;
  text-transform: uppercase;
}

/* Freeze Button */
.freeze-button {
  position: relative;
  padding: 1.25rem 4rem;
  font-size: 1.2rem;
  font-weight: 700;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: #00d9ff;
  background: transparent;
  border: 3px solid #00d9ff;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
  overflow: hidden;
  box-shadow: 
    0 0 20px rgba(0, 217, 255, 0.3),
    inset 0 0 20px rgba(0, 217, 255, 0.1);
}

.freeze-button::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(0, 217, 255, 0.3), transparent);
  transition: left 0.5s ease;
}

.freeze-button:hover::before {
  left: 100%;
}

.freeze-button:hover {
  color: #ffffff;
  background: rgba(0, 217, 255, 0.2);
  border-color: #00f0ff;
  box-shadow: 
    0 0 30px rgba(0, 217, 255, 0.6),
    0 0 50px rgba(0, 217, 255, 0.4),
    inset 0 0 30px rgba(0, 217, 255, 0.2);
  transform: translateY(-2px);
}

.freeze-button:active {
  transform: translateY(0);
  box-shadow: 
    0 0 20px rgba(0, 217, 255, 0.5),
    inset 0 0 20px rgba(0, 217, 255, 0.3);
}

/* Grid lines decoration */
.grid-lines {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-image: 
    linear-gradient(rgba(0, 217, 255, 0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0, 217, 255, 0.03) 1px, transparent 1px);
  background-size: 50px 50px;
  pointer-events: none;
  opacity: 0.5;
}

/* Responsive */
@media (max-width: 768px) {
  .ribbon {
    font-size: 0.9rem;
    padding: 0.6rem 2rem;
  }

  .title {
    font-size: 1.3rem;
  }

  .subtitle {
    font-size: 1rem;
  }

  .benefit-value {
    font-size: 4rem;
  }

  .freeze-button {
    padding: 1rem 2.5rem;
    font-size: 1rem;
  }
}

@media (max-width: 480px) {
  .benefit-value {
    font-size: 3rem;
  }

  .ribbon {
    font-size: 0.75rem;
    padding: 0.5rem 1.5rem;
  }
}
</style>