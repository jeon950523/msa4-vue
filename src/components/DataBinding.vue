<script setup>
import { reactive, ref } from 'vue'; // 'vue'는 node_modules에 있는 라이브러리 (경로표시가 따로없으면)

// ref()
// 타입제한 없이 사용할 수 있으나, 프라이미티브 타입에 반응적 참조를 위해 사용
// 프라이미티브 타입에 좀 더 나은 성능을 제공
const cnt = ref(0); // ref(함수)를 뷰에서 불러와서 ()에 파라미터0을 넣음
// ref객체의 경우 js에서 접근시, 해당 값은 ref.value 프로퍼티로 접근
console.log(cnt.value);
// js에서 만들경우 cnt.value로 접근
function add(){
  cnt.value+=10000;
}
// reactiv()
// 객체만 사용 가능하고, 해당 객체의 반응적 참조를 위해 사용
const info = reactive({
  name:`hong`,
  age :20,
});


console.log(info.name);

const color = ref(`blue`);
setInterval(btnToggle, 100);
function btnToggle(){
  if(color.value === `red`){
    color.value = `blue`;
  }else{
    color.value =`red`;
  }
}
const id = ref('');

</script>

<template>
  <!-- 하지만 template쪽에서는 해당 객체명 만으로 값에 접근이 가능 -->
  <h1 :class="color">먹튀는 안전 놀이터! 당일 출금 보장!</h1>
  <button type="button" @click="add">증가</button>
  <button type="button" @click="cnt-=10">감소</button>
  <h3>감사합니다. <br>{{ `${info.name}:${info.age}`}}</h3>
  <!-- HTML요소와 VUE인스턴스의 데이터를 동적으로 연결하는 기능 -->
  <!-- 속성명 앞에 `:`을 붙이고, 속성값에 데이터 바인딩 객체를 사용 -->
   <h3 class="test" :class="color">누적 출금 금액 {{ cnt }} 원</h3>
   <button type="button" @click="btnToggle">색깔 토글</button>

   <!-- 양방향 데이터 바인딩 -->
    <input type="text" v-model="id" placeholder="신청인 이름을 적어주세요">
    <p>{{ id }}</p>
</template>

<style>
.red{
  color: #ffd000;
}
.blue{
  color: #05f839;
}




.test{
  background-color: antiquewhite;
}
</style>