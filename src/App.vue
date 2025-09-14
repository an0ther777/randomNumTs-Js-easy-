<template>
  <div>
    <h3>До какого числа нужно загадывать?</h3> 
      <input type="number" v-model.number="beforeNumber"></input>
  </div>
  <div>
    <h3>Введите число:</h3> 
    <input type="number" v-model="number">
  </div>
  <button @click="guess" class="input">Угадать</button>
  <div v-if="message" class="input">{{ message }}</div>

  <div class="input">Загаданное число: {{ randomNum }}</div>
  <div class="input">Предел: {{ beforeNumber }}</div>
</template>

<script setup lang="ts">
import { ref, watch } from 'vue';

const number = ref<number | null>(null)
const beforeNumber = ref<number>()
let message = ref<string>('')
let randomNum = ref<number | null>(null)

watch(beforeNumber, (newVal) => {
  if(newVal > 0){
    randomNum.value = Math.floor(Math.random() * (newVal - 0 + 1)) + 0
    message.value = 'Число загадано! Попробуйте угадать.'
  }
})


function guess(){
  if (randomNum.value === null) {
    message.value = 'Сначала установите предел!'
    return
  }
  if(!number.value && number.value !== 0) {
    message.value = 'Введите число для угадывания!'
    return
  }

  if(randomNum.value === number.value){
    message.value = 'Угадал';
  } else if(randomNum.value > number.value) {
    message.value = 'Больше';
  } else if(randomNum.value < number.value) {
    message.value = 'Меньше';
  }
}
</script>

<style scoped>
.input{
  padding: 10px;
  background-color: gray;
  border-radius: 10px;
  margin: 10px;
}
</style>
