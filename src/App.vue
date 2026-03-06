<template>
  <div class="app">
    <div class="container">
      <h1>CLIMA CHILE</h1>

      <select v-model="ciudadSeleccionada" @change="obtenerClima">
        <option 
          v-for="ciudad in ciudades" 
          :key="ciudad.id" 
          :value="ciudad"
        >
          {{ ciudad.nombre }}
        </option>
      </select>

      <!-- Clima actual -->
      <div class="card actual" v-if="clima">
        <div class="actual-content">
          
          <div class="actual-info">
            <span class="label">Clima Actual</span>
            <span class="estado">
              {{ descripcionClima(clima.current.weather_code) }}
            </span>
          </div>

          <div class="actual-temp">
            <div class="icon big">
              {{ iconoClima(clima.current.weather_code) }}
            </div>
            <p class="temp">{{ clima.current.temperature_2m }}°C</p>
          </div>

        </div>
      </div>

      <!-- Clima semanal -->
      <div class="card semanal" v-if="clima">
        <h2>PRONOSTICO SEMANAL</h2>

        <div class="semana">
          <div 
            class="dia"
            v-for="(dia, index) in clima.daily.time"
            :key="index"
          >
            <p>{{ formatearFecha(dia) }}</p>

            <div class="icon">
              {{ iconoClima(clima.daily.weather_code[index]) }}
            </div>

            <p>
              {{ descripcionClima(clima.daily.weather_code[index]) }}
            </p>

            <p>
              {{ clima.daily.temperature_2m_max[index] }}° /
              {{ clima.daily.temperature_2m_min[index] }}°
            </p>
          </div>
        </div>
        <div class="motorniko">
          <h2>@MOTORNIKO.dev</h2>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue"

const ciudades = [
  { id: 1, nombre: "Arica", lat: -18.4746, lon: -70.2979 },
  { id: 2, nombre: "Iquique", lat: -20.2133, lon: -70.1503 },
  { id: 3, nombre: "Antofagasta", lat: -23.6509, lon: -70.3975 },
  { id: 4, nombre: "La Serena", lat: -29.9027, lon: -71.2519 },
  { id: 5, nombre: "Santiago", lat: -33.4489, lon: -70.6693 },
  { id: 6, nombre: "Concepción", lat: -36.8270, lon: -73.0498 },
  { id: 7, nombre: "Puerto Montt", lat: -41.4693, lon: -72.9411 }
]

const ciudadSeleccionada = ref(ciudades[4])
const clima = ref(null)

const obtenerClima = async () => {
  const { lat, lon } = ciudadSeleccionada.value

  const res = await fetch(
    `https://api.open-meteo.com/v1/forecast?latitude=${lat}&longitude=${lon}&current=temperature_2m,weather_code&daily=weather_code,temperature_2m_max,temperature_2m_min&timezone=America/Santiago`
  )

  clima.value = await res.json()
}

onMounted(() => {
  obtenerClima()
})

const descripcionClima = (code) => {
  const codigos = {
    0: "Despejado",
    1: "Mayormente despejado",
    2: "Parcialmente nublado",
    3: "Nublado",
    45: "Niebla",
    48: "Niebla",
    51: "Llovizna",
    61: "Lluvia",
    71: "Nieve",
    95: "Tormenta"
  }
  return codigos[code] || "Clima desconocido"
}

const iconoClima = (code) => {
  const iconos = {
    0: "☀️",
    1: "🌤️",
    2: "⛅",
    3: "☁️",
    45: "🌫️",
    48: "🌫️",
    51: "🌦️",
    61: "🌧️",
    71: "❄️",
    95: "⛈️"
  }
  return iconos[code] || "🌡️"
}

const formatearFecha = (fecha) => {
  return new Date(fecha).toLocaleDateString("es-CL", {
    weekday: "short",
    day: "numeric"
  })
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&display=swap');

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

.app {
  background: #000;
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  font-family: 'Inter', sans-serif;
  color: white;
  overflow: hidden;
}

.container {
  width: 1100px;
  height: 94vh;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

/* Título */
h1 {
  text-align: center;
  letter-spacing: 6px;
  font-weight: 400;
}

/* Selector */
select {
  align-self:flex-start;
  text-align: center;
  width: 250px;
  height: 50px;
  font-size: 18px;
  padding: 10px 15px;
  border-radius: 14px;
  background: rgba(255,255,255,0.05);
  backdrop-filter: blur(20px);
  border: 1px solid rgba(255,255,255,0.15);
  color: white;
  outline: none;
  cursor: pointer;
}

select option {
  color: black;
}

/* BASE CARD */
.card {
  position: relative;
  background: rgba(255,255,255,0.04);
  backdrop-filter: blur(30px);
  border: 1px solid rgba(255,255,255,0.1);
  border-radius: 28px;
  padding: 35px;
  display: flex;
  flex-direction: column;
  overflow: hidden; /* 🔥 evita que algo sobresalga */
}

/* Gloss */
.card::before {
  content: "";
  position: absolute;
  top: 0;
  left: 0;
  height: 20%;
  width: 100%;
  background: linear-gradient(
    to bottom,
    rgba(255,255,255,0.15),
    transparent
  );
  pointer-events: none;
}

/* CARD ACTUAL */
.actual {
  flex: 0.6;
  display: flex;
  justify-content: center;
}

.actual-content {
  width: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 20px;
}

.actual-info {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  text-align: right;
}

.label {
  font-size: 0.9rem;
  letter-spacing: 3px;
  opacity: 0.7;
  text-transform: uppercase;
}

.estado {
  font-size: 1rem;
  margin-top: 6px;
}

.actual-temp .temp {
  font-size: 3rem;
  font-weight: 300;
}

/* CARD SEMANAL */
.semanal {
  flex: 1;
  padding-bottom: 100px;
}

.semanal h2 {
  margin-top: 10px;
  margin-bottom: 30px;
  font-weight: 400;
  letter-spacing: 3px;
  font-size: 0.9rem;
  opacity: 0.7;
}

.semana {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 18px;
  flex: 1;
  align-items: stretch;
}

.dia {
  margin-top: 25px;
  background: rgba(255,255,255,0.03);
  border-radius: 20px;
  padding: 20px;
  border: 1px solid rgba(255,255,255,0.08);
  text-align: center;
  font-size: 1rem;
  display: flex;
  flex-direction: column;
  justify-content: center;
  height: 250px;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  will-change: transform;
}

/* Hover elegante sin romper bordes */
.dia:hover {
  transform: translateY(-8px);
  box-shadow: 0 20px 40px rgba(0,0,0,0.4);
}

.dia p {
  margin: 6px 0;
}

.motorniko {
  margin-top: 40px;
  font-weight: 400;
  letter-spacing: 3px;
  font-size: 0.9rem;
  opacity: 0.7;
}
</style>