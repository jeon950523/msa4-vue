<script setup>
// template 컨텐츠를 부모 컴포넌트에서 자식 컴포넌트에 전달하고, 자식 컴포넌트에서 렌더링처리

import { ref } from 'vue';
import SlotChild from './SlotChild.vue';

const count = ref(0);

</script>

<template>

<h1>슬롯</h1>
<button type="button" @click="count++">증가</button>
<p>{{ count }}</p>
<SlotChild>
  <h2>보내줄 슬롯: {{ count }}</h2>  
</SlotChild>
</template>
<style scoped>

</style>