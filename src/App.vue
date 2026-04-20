<script setup>
import DataBinding from './components/DataBinding.vue';
import EventHandling from './components/EventHandling.vue';
import ConditionalRendering from './components/ConditionalRendering.vue';
import ListRendering from './components/ListRendering.vue';
import Watchers from './components/Watchers.vue';
import Props from './components/Props.vue';
import Slot from './components/Slot.vue';
import MyTransition from './components/MyTransition.vue';
import Test from './components/Test.vue';
import Lifecycle from './components/Lifecycle.vue';
import { ref } from 'vue';

const flgLifecycle = ref(true);
 // js코드
</script>

<template>
  <DataBinding v-if="false"/>
  <EventHandling v-if="false"/>
  <ConditionalRendering v-if="false"/>
  <ListRendering v-if="false"/>
  <Watchers v-if="false"/>
  <Props v-if="false"/>
  <Slot v-if="false"/>
  <MyTransition v-if="false"/>
  <Test v-if="false"/>
  <Lifecycle v-if="flgLifecycle"/>
  <!-- html -->
<button type="button" @click="flgLifecycle = !flgLifecycle">라이프 사이클 컴포넌트 토글</button>
</template>
<style>
/* css  */
</style>

