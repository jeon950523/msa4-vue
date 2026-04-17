<script setup>
import axios from 'axios';
import { ref } from 'vue';


const arr = [3,5,2,1];
const data = ref([]);
async function getPicsum(){
  try{
    const url = `https://picsum.photos/v2/list?page=2&limit=10`;
    const res = await axios.get(url);
    data.value=[...data.value, ...res.data];
  }
  catch(error){
    console.log(error);
  }
}



</script>

<template>
<h1>리스트 렌더링</h1>
<button type="button" @click="getPicsum">추가</button>
<div class="container">
  <div class="card" v-for="item in data":key="item.id">
    <div class="card-img" :style="{backgroundImage:`url('${item.download_url}')`}"></div>
    <span>{{ item.author }}</span>
  </div>
</div>

<div v-for="value in 4">
  <p>{{ value }}회</p>
</div>
<br>
<template v-for="value in 4">
  <p>{{ value }}회</p>
</template>
<br>
<div v-for="(val,key) in arr" :key="key"> <!-- 키 = vue가 어떤DOM요소가 어떤 데이터와 연결되있는지 알게하기위해서 -->
  <p>{{ val }}</p>
</div>

</template>
<style scoped>
.container{
  padding: 20px;
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap:10px;
}
.card{
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 10px;
}

.card-img{
  padding-top: 60%;
  background-repeat: no-repeat;
  background-position: center;
  background-size: cover;
}
</style>