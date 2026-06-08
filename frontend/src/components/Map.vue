<template>
  <div class="map-page">
    <!-- Search bar -->
    <div class="search-bar container-fluid mt-3">
      <form class="d-flex shadow-sm rounded" role="search">
        <input 
          class="form-control me-2" 
          type="search" 
          placeholder="Translate your text..." 
          aria-label="Search"
        />
        <button class="btn btn-success" type="submit">Translate</button>
      </form>
    </div>

    <!-- Map image -->
    <div class="map-container">
      <img src="../assets/India.png" alt="India Map" class="map-img"/>
    </div>
    <div class="label kerala" style="left: 517px; top: 577px;">
      {{ translations.kerala }}
    </div>
    <div class="label tamil-nadu" style="left: 646px; top: 573px;">
      {{ translations.tamilNadu }}
    </div>
    <div class="label andhra-pradesh" style="left: 682px; top: 482px;">
      {{ translations.andhraPradesh }}
    </div>
    <div class="label karnataka" style="left: 466px; top: 523px;">
      {{ translations.karnataka }}
    </div>
    <div class="label goa" style="left: 459px; top: 493px;">
      {{ translations.goa }}
    </div>
    <div class="label maharashtra" style="left: 428px; top: 440px;">
      {{ translations.maharashtra }}
    </div>
    <div class="label orissa" style="left: 751px; top: 417px;">
      {{ translations.orissa }}
    </div>
  </div>
</template>

<script setup>
document.addEventListener("click", function(event) {
    const x = event.clientX;
    const y = event.clientY;
    console.log(`Clicked at: (${x}, ${y})`);
});

import { reactive } from 'vue'

// Store translated meanings here
const translations = reactive({
  kerala: "Kerala", 
  tamilNadu: "Tamil Nadu",    
  andhraPradesh: "Andhra Pradesh",
  karnataka: "Karnataka",
  goa: "Goa",
  maharashtra: "Maharashtra",
  orissa: "Orissa"
})

// Example: after fetching translations from API
function updateTranslations(data) {
  translations.kerala = data.kerala   
  translations.tamilNadu = data.tamilNadu 
  translations.andhraPradesh = data.andhraPradesh
  translations.karnataka = data.karnataka
  translations.goa = data.goa
  translations.maharashtra = data.maharashtra
  translations.orissa = data.orissa
}
</script>

<style scoped>
.map-page {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background: linear-gradient(135deg, #f0f4f8, #d9e4ec);
  font-family: 'Segoe UI', sans-serif;
  position: relative;
}

/* Search bar styling */
.search-bar form {
  background: #fff;
  padding: 0.5rem 1rem;
  border-radius: 8px;
}
.search-bar input {
  border-radius: 6px;
}
.search-bar button {
  border-radius: 6px;
  font-weight: 500;
}

/* Map container */
.map-container {
  flex: 1;
  display: flex;
  justify-content: center;
  align-items: center;
}

/* Map image styling */
.map-img {
  max-width: 100%;
  max-height: 85vh;
}

.label {
  position: absolute;   /* allows pixel placement */
  font-size: 14px;
}
</style>
