<script setup>

// 자식 컴포넌트에서는 defineProps()를 이용해 넘어온 데이터 선언
// 이때 부모 컴포넌트에서 넘겨줄 때 사용한 키를 사용해 선언
// 데이터 타입도 지정해 줘야함
// defineProps(['cnt','page']);
const props = defineProps({
  'cnt': Number,
  'page': Number,
});
// defineProps(['cnt']); {{cnt}}로 써도됨

// 자식 컴포넌트에서는 defineEmits()를 이용해 넘어온 컴포넌트 이벤트 선언
// 이때 부모 컴포넌트에서 넘겨줄 때 사용한 이벤트 명을 사용해 선언
defineEmits(['minusCnt']); //const emit = defineEmits([])로 $emit대신 명시적으로 선언해서 사용가능, emit으로

</script>

<template>  
<h1>페이지:{{props.page}} 프롭스 자식 컴포넌트: {{ props.cnt }}</h1>
<button type="button" @click="$emit('minusCnt', 10)">감소(자식쪽)</button>
</template>

<style scoped>

</style>