<!-- pages/index.vue -->
<template>
  <main class="hero-content">

    <div class="ribbon" style="margin-bottom: 0;">
      GASOLINA TOP TIER
    </div>  

    <div>
      <img src="/logo-arco.png" class="outlined-png" alt="Chevron Logo" style="width: 160px; height: auto; margin: 20px;" >
    </div>

    <div class="main-title">
      mL ADICIONALES POR LITRO
    </div>

    <div class="exclusive-block">

      <div class="exclusive-word">
        EXCLUSIVO
      </div>

      <div class="value glowing" style="">
        +{{ formattedValue }}
      </div>

      <div class="unit" style="margin-top: 16px;">
        mL ADICIONALES
      </div>

    </div>

      <button class="freeze-button" @click="handleFreeze" style="margin-top: 55px;">
        CONGELAR BENEFICIO
      </button>

  </main>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import { computed } from 'vue'

const value = ref(0.502)
let interval: ReturnType<typeof setInterval> | null = null

const formattedValue = computed(() => {
  return value.value.toFixed(3)
})

function updateValue() {
  value.value = Math.random()
}

onMounted(() => {
  updateValue()           // valor inicial
  interval = setInterval(updateValue, 1000)
})

onUnmounted(() => {
  if (interval) clearInterval(interval)
})
</script>

<style scoped lang="css">

@import url('https://fonts.googleapis.com/css2?family=Electrolize&display=swap');

.outlined-png {
  filter:
    drop-shadow(0 0 0 #ffffff)     /* borde negro de 1px (ajusta el offset) */
    drop-shadow(0 0 0 #fff)
    drop-shadow(0 0 0 #fff)
    drop-shadow(0 0 0 #fff);    /* repite según grosor deseado */

  /* Versión más limpia y común para borde de ~1-2px */
  filter: drop-shadow(1px 1px 0 white)
          drop-shadow(-1px -1px 0 white)
          drop-shadow(1px -1px 0 white)
          drop-shadow(-1px 1px 0 white);
}

.electrolize-regular {
  font-family: "Electrolize", sans-serif;
  font-weight: 400;
  font-style: normal;
}
.hero-content {
  text-align: center;
  padding: 2rem 1rem;
  max-width: 90vw;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0rem;
  font-weight: 100;
}

.main-title {
  font-size: clamp(1.8rem, 6vw, 1.8rem);
  font-weight: 400;
  letter-spacing: 1px;
  text-transform: uppercase;
  color: #e0e0ff;
  line-height: 1;
  margin-bottom: 1rem;
  margin: 0;
}

.exclusive-block {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.4rem;           /* espacio entre líneas */
}

.exclusive-word {
  color: #ffd700;
  font-size: clamp(1.6rem, 9vw, 1.6rem);
  font-weight: 900;
  letter-spacing: 0px;
  text-shadow: 
    0 0 12px #ffd70099,
    0 0 30px #ffd70066;
}

.value {
  margin: 25px 25px;
  color: #00ff9d;
  font-family: "Electrolize", sans-serif;
  font-weight: 400;
  font-style: normal;

  font-size: clamp(3rem, 11vw, 7rem);
  font-weight: 900;
  letter-spacing: 2px;
  min-width: 140px;
  line-height: 1;
}

.glowing {
  text-shadow: 
    0 0 12px  #00ff9ddd,
    0 0 25px  #00ff9daa,
    0 0 45px  #00ff9d77,
    0 0 70px  #00ff9d44;
  animation: glow-pulse 2.2s ease-in-out infinite alternate;
}

@keyframes glow-pulse {
  from {
    text-shadow: 
      0 0 12px  #00ff9ddd,
      0 0 25px  #00ff9daa,
      0 0 45px  #00ff9d77,
      0 0 70px  #00ff9d44;
  }
  to {
    text-shadow: 
      0 0 25px  #00ff9dff,
      0 0 50px  #00ff9dee,
      0 0 90px  #00ff9dbb,
      0 0 140px #00ff9d66;
  }
}

.unit {
  color: #ffffff;
  font-size: clamp(1.8rem, 5vw, 1.8rem);
  font-weight: 400;
  opacity: 0.92;
  letter-spacing: 0px;
  position:relative;
  margin: 0;
}

.unit::after{
    content:"";
    position:absolute;
    left:50%;
    transform:translateX(-50%);
    transform: translateY(-100%);
    bottom:6px;

    width:120%;
    height:40px;

    /* Capa principal */
    background:
        /* Núcleo central ultra fino */
        radial-gradient(
            ellipse at center,
            rgba(255,255,255,1) 0%,
            rgba(200,255,120,1) 8%,
            rgba(120,255,60,0.9) 15%,
            rgba(60,255,40,0.6) 25%,
            rgba(0,255,120,0.3) 40%,
            rgba(0,255,120,0.0) 65%
        );

    /* Comprime verticalmente para efecto anamórfico */
    transform:translateX(-50%) translateY(80%) scaleY(0.18);

    filter: blur(2px);

    pointer-events:none;
}

.freeze-btn {
  margin-top: 2rem;
  padding: 1.2rem 3rem;
  font-size: clamp(1.4rem, 4.5vw, 2rem);
  font-weight: 700;
  text-transform: uppercase;
  color: white;
  background: #1e40af;
  border: 2px solid #3b82f6;
  cursor: pointer;
  position: relative;
  overflow: hidden;
  transition: all 0.3s ease;
  box-shadow: 0 0 25px rgba(59, 130, 246, 0.6);
}

/* resto del estilo del botón igual que antes... */
.freeze-btn::before {
  content: '';
  position: absolute;
  inset: -2px;
  background: conic-gradient(
    from var(--angle, 0deg),
    transparent 0deg,
    #60a5fa 60deg,
    #3b82f6 120deg,
    #60a5fa 180deg,
    transparent 300deg
  );

  z-index: -1;
  animation: rotate 3.8s linear infinite;
  opacity: 0.85;
}

.freeze-btn:hover {
  background: #1e3a8a;
  box-shadow: 0 0 40px rgba(59, 130, 246, 0.9);
  transform: translateY(-4px);
}

@keyframes rotate {
  to { --angle: 360deg; }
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

.ribbon {
  font-size: 1.3rem;
  font-weight: bold;
  color: #fff;
  text-shadow: 0 1px 3px rgba(0,0,0,0.7); /* más sombra para contraste en tonos oscuros */

  --s: 1.8em;   /* tamaño puntas */
  --d: 0.5em;   /* profundidad */
  --c: 0.8em;   /* corte central */

  padding: 0 calc(var(--s) + var(--d) + 0.5em) var(--d);
  line-height: 1.8;

  background:
    /* Degradado principal: oro oxidado / pátina con óxido */
    linear-gradient(135deg,
      #8B6F47 0%,     /* bronce oxidado oscuro / marrón oro viejo */
      #A67C00 15%,    /* oro envejecido con algo de óxido */
      #D4A017 30%,    /* dorado medio con pátina */
      #E8C55A 45%,    /* oro brillante pero desgastado */
      #C68E17 60%,    /* transición a tonos más oscuros/óxido */
      #9C6F1A 75%,    /* marrón rojizo oxidado */
      #7A5A2F 90%,    /* pátina final oscura con óxido */
      #6B4C1F 100%    /* casi negro-bronce oxidado */
    ),
    /* Capa de "óxido/suciedad" sutil (mezcla multiply para envejecer) */
    linear-gradient(45deg,
      rgba(139, 69, 19, 0.25) 0%,   /* marrón óxido rojizo */
      rgba(139, 69, 19, 0.15) 50%,
      rgba(34, 139, 34, 0.08) 100%  /* toque verde pátina/óxido de cobre */
    ),
    /* Mantengo la sombra/transparencia original de la forma de ribbon */
    linear-gradient(90deg,
      #0004 var(--d),
      #0000 0 calc(100% - var(--d)),
      #0004 0
    )
    50% / calc(100% - 2 * var(--s)) 100% no-repeat;

  background-blend-mode: multiply, multiply, normal; /* multiply para que el óxido se integre */

  clip-path: polygon(
    0 100%,
    var(--s) 100%,
    calc(var(--s) + var(--d)) calc(100% - var(--d)),
    calc(100% - var(--s) - var(--d)) calc(100% - var(--d)),
    calc(100% - var(--s)) 100%,
    100% 100%,
    calc(100% - var(--c)) calc(50% + var(--d)/2),
    100% var(--d),
    calc(100% - var(--s)) var(--d),
    calc(100% - var(--s) - var(--d)) 0,
    calc(var(--s) + var(--d)) 0,
    var(--s) var(--d),
    0 var(--d),
    var(--c) calc(50% + var(--d)/2)
  );

  width: fit-content;

  /* Efecto metálico/oxidado extra: brillo tenue + sombras internas */
  box-shadow:
    inset 0 3px 8px rgba(255, 215, 0, 0.25),     /* reflejo dorado tenue */
    inset 0 -4px 10px rgba(139, 69, 19, 0.4),    /* sombra oxidada abajo */
    0 5px 15px rgba(0,0,0,0.5);                  /* elevación general */
}
</style>