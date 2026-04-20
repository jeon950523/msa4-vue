<script setup>
import { onBeforeMount, onBeforeUnmount, onBeforeUpdate, onMounted, onUnmounted, onUpdated, ref } from 'vue';

const cnt = ref(0);

onBeforeMount(()=>{
  console.log('onbeformount', cnt.value);
});

onMounted(()=>{
  cnt.value++;
  console.log('onmounted', cnt.value);
});

onBeforeUpdate(()=>{
console.log('onbeforeupdate');
});

onUpdated(()=>{
console.log('onupdated', cnt.value);
});

onBeforeUnmount(()=>{
  console.log('onbeforeunpmount');
});

onUnmounted(()=>{
  console.log('onunmounted');
})
</script>

<template>

<h1>라이프 사이클:{{ cnt }}</h1>
<button type="button" @click="cnt++">증가</button>

</template>

<style scoped>

</style>