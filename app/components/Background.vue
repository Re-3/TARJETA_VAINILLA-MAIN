<template>
  <canvas ref="canvasRef" class="space-bg" />
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted, watch } from "vue";
import * as THREE from "three";

const canvasRef = ref<HTMLCanvasElement | null>(null);

// Nota: Asegúrate de que useColorMode() inyecte la clase '.light-mode' al body/html para el main.css
const colorMode = useColorMode(); 
let renderer: THREE.WebGLRenderer;
let animId: number;
let scene: THREE.Scene;
let camera: THREE.PerspectiveCamera;
let dustPoints: THREE.Points;
let nebPoints: THREE.Points;

// Nuevas constantes base adaptadas a la paleta humo beige
const DARK_BG = new THREE.Color(0x111015);  // Fondo oscuro cálido profundo
const LIGHT_BG = new THREE.Color(0xf5f5dc); // Fondo beige humo claro

onMounted(() => {
  const canvas = canvasRef.value;
  if (!canvas) return;

  scene = new THREE.Scene();
  scene.background = new THREE.Color(DARK_BG);
  // Se redujo un poco el valor (de 0.025 a 0.018) para que el humo se disperse de forma más suave
  scene.fog = new THREE.FogExp2(0x111015, 0.018);

  camera = new THREE.PerspectiveCamera(
    75,
    window.innerWidth / window.innerHeight,
    0.1,
    1000,
  );
  camera.position.z = 5;

  renderer = new THREE.WebGLRenderer({ canvas, antialias: true });
  renderer.setSize(window.innerWidth, window.innerHeight);
  renderer.setPixelRatio(window.devicePixelRatio);

  // ── Estrellas / Destellos de luz ────────────────────────────────────────
  const starCount = 3000; // Reducido un poco para limpiar el fondo de humo
  const starPos = new Float32Array(starCount * 3);
  for (let i = 0; i < starCount * 3; i++) {
    starPos[i] = (Math.random() - 0.5) * 300;
  }
  const starGeo = new THREE.BufferGeometry();
  starGeo.setAttribute("position", new THREE.BufferAttribute(starPos, 3));
  const starMat = new THREE.PointsMaterial({
    color: 0xffffff,
    size: 0.07,
    transparent: true,
    opacity: 0.8,
  });
  scene.add(new THREE.Points(starGeo, starMat));

  // ── Polvo / Partículas del Humo Principal ───────────────────────────────
  const dustCount = 900;
  const dustPos = new Float32Array(dustCount * 3);
  for (let i = 0; i < dustCount * 3; i++) {
    dustPos[i] = (Math.random() - 0.5) * 60;
  }
  const dustGeo = new THREE.BufferGeometry();
  dustGeo.setAttribute("position", new THREE.BufferAttribute(dustPos, 3));
  const dustMat = new THREE.PointsMaterial({
    color: 0xf4d0a4, // Color oro viejo/beige por defecto
    size: 0.14,      // Un poco más grandes para emular acumulaciones de humo
    transparent: true,
    opacity: 0.35,
  });
  dustPoints = new THREE.Points(dustGeo, dustMat);
  scene.add(dustPoints);

  // ── Nebulosa / Nube Secundaria de Humo ─────────────────────────────────
  const nebCount = 500;
  const nebPos = new Float32Array(nebCount * 3);
  for (let i = 0; i < nebCount * 3; i++) {
    nebPos[i] = (Math.random() - 0.5) * 40;
  }
  const nebGeo = new THREE.BufferGeometry();
  nebGeo.setAttribute("position", new THREE.BufferAttribute(nebPos, 3));
  const nebMat = new THREE.PointsMaterial({
    color: 0xcc9966, // Tono café arena/canela suave
    size: 0.22,      // Mayor tamaño para que parezcan ráfagas de humo difuminadas
    transparent: true,
    opacity: 0.25,
  });
  nebPoints = new THREE.Points(nebGeo, nebMat);
  scene.add(nebPoints);

  // ── Mouse parallax ───────────────────────────────────
  let mouseX = 0,
    mouseY = 0;
  const onMouseMove = (e: MouseEvent) => {
    mouseX = (e.clientX / window.innerWidth - 0.5) * 0.6;
    mouseY = (e.clientY / window.innerHeight - 0.5) * 0.6;
  };
  window.addEventListener("mousemove", onMouseMove);

  // ── Resize ───────────────────────────────────────────
  const onResize = () => {
    camera.aspect = window.innerWidth / window.innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(window.innerWidth, window.innerHeight);
  };
  window.addEventListener("resize", onResize);

  // ── Cambio de tema reactivo ──────────────────────────
  watch(
    () => colorMode.value,
    (mode) => {
      const isLight = mode === "light";

      // Ajuste dinámico de los fondos utilizando los nuevos colores beige
      scene.background = isLight
        ? new THREE.Color(0xf5f5dc) // Humo beige claro
        : new THREE.Color(0x111015); // Humo oscuro cálido

      scene.fog = isLight
        ? new THREE.FogExp2(0xf5f5dc, 0.015) // Neblina más suave en el modo claro
        : new THREE.FogExp2(0x111015, 0.018);

      // Cambios de color reactivos para las partículas de humo
      (dustPoints.material as THREE.PointsMaterial).color.set(
        isLight ? 0x8b5a2b : 0xf4d0a4, // Bronce profundo de día, oro viejo de noche
      );
      (dustPoints.material as THREE.PointsMaterial).opacity = isLight
        ? 0.4
        : 0.35;

      (nebPoints.material as THREE.PointsMaterial).color.set(
        isLight ? 0xd2b48c : 0xcc9966, // Humo canela de día, arena de noche
      );
      (nebPoints.material as THREE.PointsMaterial).opacity = isLight
        ? 0.35
        : 0.25;

      // Suavizar las estrellas según el fondo para no perder legibilidad
      starMat.opacity = isLight ? 0.3 : 0.7;
    },
    { immediate: true },
  );

  // ── Loop de animación ─────────────────────────────────────────────
  let t = 0;
  const animate = () => {
    animId = requestAnimationFrame(animate);
    t += 0.0002; // Movimiento ligeramente más lento para simular la densidad del humo

    dustPoints.rotation.y = t * 0.3;
    dustPoints.rotation.x = t * 0.1;
    nebPoints.rotation.y = -t * 0.2;
    nebPoints.rotation.x = t * 0.08;

    camera.position.x += (mouseX - camera.position.x) * 0.025;
    camera.position.y += (-mouseY - camera.position.y) * 0.025;
    camera.lookAt(scene.position);

    renderer.render(scene, camera);
  };
  animate();

  onUnmounted(() => {
    cancelAnimationFrame(animId);
    window.removeEventListener("mousemove", onMouseMove);
    window.removeEventListener("resize", onResize);
    renderer.dispose();
  });
});
</script>

<style scoped>
.space-bg {
  position: fixed;
  inset: 0;
  z-index: 0;
  /* Mantiene la sincronía visual del canvas con el fondo de la página */
  transition: background 0.8s ease; 
}
</style>
