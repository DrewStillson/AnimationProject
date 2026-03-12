<template>
  <div class = "app">
    <h1>Card Matching Game!</h1>

    <div class = "card-grid">
      <div 
        v-for = "card in cards"
        :key = "card.id"
        class = "flip-card"
        @click = "toggleCard(card.id)"
      >
        <transition name = "flip" mode = "out-in">
          <Card
            v-if = "!card.flipped"
            :key = "'back-' + card.id"
            class = "game-card"
          >
            <template #content>
              <div class = "card-face back-face">
                Card {{ card.label }}
              </div>
            </template>
          </Card>

          <Card
            v-else
            :key = "'front-' + card.id"
            class = "game-card"
            :class = "card.color"
          >
            <template #content>
              <div class = "card-face front-face"></div>
            </template>
          </Card>
        </transition>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import Card from 'primevue/card'

const cards = ref([
    { id: 1, label: 1, color: 'red-card', flipped: false },
    { id: 2, label: 2, color: 'blue-card', flipped: false },
    { id: 3, label: 3, color: 'green-card', flipped: false },
    { id: 4, label: 4, color: 'yellow-card', flipped: false },
    { id: 5, label: 5, color: 'red-card', flipped: false },
    { id: 6, label: 6, color: 'blue-card', flipped: false },
    { id: 7, label: 7, color: 'green-card', flipped: false },
    { id: 8, label: 8, color: 'yellow-card', flipped: false }
])

cards.value.sort(() => Math.random() - 0.5)

function toggleCard(id) {
    const card = cards.value.find(c => c.id === id)
    if (card) {
        card.flipped = !card.flipped
    }
}
</script>

<style scoped>
.app {
  min-height: 100vh;
  padding: 2rem;
  background-color: #f4f4f4;
  text-align: center;
}

h1 {
  margin-bottom: 2rem;
}

.card-grid {
  display: grid;
  grid-template-columns: repeat(4, 140px);
  gap: 1.5rem;
  justify-content: center;
}

.flip-card {
  cursor: pointer;
}

.game-card {
  width: 140px;
  height: 180px;
  overflow: hidden;
}

:deep(.p-card) {
  height: 100%;
}

:deep(.p-card-body) {
  height: 100%;
  padding: 0;
}

:deep(.p-card-content) {
  height: 100%;
  padding: 0;
}

.card-face {
  width: 100%;
  height: 180px;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 1.2rem;
  font-weight: bold;
}

.back-face {
  background-color: white;
  color: black;
}

.red-card .front-face {
  background-color: red;
}

.blue-card .front-face {
  background-color: blue;
}

.green-card .front-face {
  background-color: green;
}

.yellow-card .front-face {
  background-color: yellow;
}

.flip-enter-active,
.flip-leave-active {
  transition: transform 0.4s ease, opacity 0.4s ease;
}

.flip-enter-from,
.flip-leave-to {
  transform: rotateY(90deg);
  opacity: 1;
}
</style>