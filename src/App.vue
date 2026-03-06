<script setup>
import colorsList from './assets/data/colorsList.json'
import { ref } from 'vue'

const selectedColor = ref('rgb(245, 245, 245)')

const copyText = (text) => {
  navigator.clipboard.writeText(text)
  alert(`${text} has been copied`)
}
</script>

<template>
  <header><h1>Sélectionnez une couleur</h1></header>

  <main>
    <div>
      <div class="palette" v-for="colors in colorsList" :key="colors">
        <div
          class="oneColor"
          v-for="color in colors"
          :key="color[0]"
          :style="{ background: color }"
          :class="{ boxShadow: selectedColor === color }"
          @click="selectedColor = color"
        ></div>
      </div>
    </div>
    <div class="secondPart">
      <p @click="copyText(selectedColor)">{{ selectedColor }}</p>
      <div
        class="selectedColor"
        :style="{ background: selectedColor }"
        @click="copyText(selectedColor)"
      ></div>
    </div>
  </main>
</template>

<style scoped>
h1 {
  font-size: 25px;
  text-align: center;
  margin-top: 30px;
}

main {
  display: flex;
  justify-content: center;
  margin-top: 70px;
}

main > div {
  flex: 1;
  justify-content: center;
  text-align: center;
}

.oneColor {
  width: 30px;
  height: 30px;
  border-radius: 5px;
  gap: 10px;
  margin-bottom: 10px;
  cursor: pointer;
}

.boxShadow {
  box-shadow: 0 0 10px black;
}

.palette {
  display: flex;
  gap: 10px;
  justify-content: center;
  align-items: center;
}

.selectedColor {
  width: 200px;
  height: 200px;
  border-radius: 5px;
  cursor: pointer;
}
.secondPart {
  display: flex;
  justify-content: center;
  align-items: center;
  flex-direction: column;
}

.secondPart > p {
  font-size: 16px;
  margin-bottom: 20px;
  cursor: pointer;
}
</style>
