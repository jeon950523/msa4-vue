<script setup>
import { ref } from 'vue';

const count = ref(0);

function resetcount(num){
  count.value = num;
};
</script>

<template>
<h1>이벤트 핸들링:{{ count }}</h1>
<button type="button" @mousemove="count++">인라인 핸들러</button>
<button type="button"@click="resetcount(5)">메소드 핸들러</button>
<input @keydown.up="count++" @keydown.down="count--" v-model="count">버튼</input>

</template>

<style>

</style>