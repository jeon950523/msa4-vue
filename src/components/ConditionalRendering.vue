<script setup>
import { ref } from 'vue';

const flg = ref(true);
const num = ref(0);
setInterval(()=>{num.value++}, 100);



</script>

<template>
  <button type="button" @click="flg=!flg">온오프</button>
  <h1 v-show="flg">브이 쇼</h1> <!--요소를 보여주고 안보여주고, 자주 보여주는 요소일경우-->
  <h1 v-if="num % 3 === 0"style="color:pink;">핑크</h1> <!--요소 자체를 없앴다가 다시 넣음, 가끔 보여주는 요소일경우-->
  <h1 v-else-if="num % 2 === 0" style="color: beige;">베이지</h1>
  <h1 v-else-if="num % 5 === 0" style="color: green;">그린</h1>
  <h1 v-else style="color:red;">없음</h1>
  
</template>

<style>

</style>