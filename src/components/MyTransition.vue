<script setup>
import { ref, Transition } from 'vue';

//빌트인 컴포넌트 = 기본적으로 내장된
const flg = ref(false);

</script>

<template>

<h1>마이 트랜지션</h1>
<button type="button" @click="flg=!flg">토글</button>
<Transition name="box1">
  <div class="box" v-if="flg"></div>

</Transition>

</template>

<style scoped>
.box{
  width: 200px;
  height: 200px;
  background-color: bisque;
}
/* 등장 애니메이션 */
.box1-enter-from{
  opacity: 0;
}
.box1-enter-active{
  transition: opacity 1s ease;
}
.box1-enter-to{
  transform: translateX(0);
}
/* 퇴장 애니메이션 */
.box1-leave-from{
  opacity: 1;
}
.box1-leave-active{
  transition: all 2s;
}
.box1-leave-to{
  transform: translateX(500px);
}




</style>