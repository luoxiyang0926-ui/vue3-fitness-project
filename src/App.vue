<script setup>
import WelcomeVue from "./components/pages/Welcome.vue";
import Layout from "./components/layouts/Layout.vue";
import Workout from "./components/pages/Workout.vue";
import DashboardVue from "./components/pages/Dashboard.vue";

import { ref, computed,onMounted } from "vue";
import { workoutProgram } from "./utils";
let defaultData = {};
for (let workoutIdx in workoutProgram) {
  // 得到每一天的训练内容，训练内容包括热身组、训练组
  const workoutData = workoutProgram[workoutIdx];
  // 创建一个对象，用来保存训练内容
  defaultData[workoutIdx] = {};
  // 得到一天训练中的训练组并放到默认数组中
  for (let e of workoutData.workout) {
    defaultData[workoutIdx][e.name] = "";
  }
}
// 显示当前组件
const currentComponent = ref(1);
const data = ref(defaultData); // {1-30天的训练计划，里面有对当天训练的描述锻炼内容}
// 选择训练计划，表示是那一天的训练计划
const selectedWorkout = ref(-1);

// 定义变量来实现哪些天训练完了，哪些天没有训练，从而控制按钮是否能点击
const isWorkoutComplete = computed(() => {
  // 获取当天训练计划
  const currWorkout = data.value?.[selectedWorkout.value];
  if (!currWorkout) return false;
  // 获得对象里面的所有值，every() 是数组方法，检查数组中所有元素是否都满足箭头函数中的条件，全部满足则返回 true
  // !!ex 是将变量 ex 转换为布尔值的写法：如果 ex 是有效值（非 null、undefined、''、0 等），!!ex 结果为 true
  const isCompleteCheck = Object.values(currWorkout).every((ex) => !!ex);
  return isCompleteCheck;
});

const firstIncompleteWorkoutIndex = computed(() => {
  const allWorkouts = data.value;
  if (!allWorkouts) return -1;
  // bject.entries(allWorkouts)把对象转化为键值对[[key1, value1], [key2, value2], ...]
  // 所以得到的index就是key，而workout就是value（是一个对象）
  for (const [index, workout] of Object.entries(allWorkouts)) {
    const isComplete = Object.values(workout).every((ex) => !!ex);
    // 如果有一天的一项没有完成，那么就把这一天给返回出去
    if (!isComplete) {
      return parseInt(index);
    }
  }
  //所有的都完成了
  return -1;
});

// 选择显示的页面
function handleChangeDispay(idx) {
  currentComponent.value = idx;
}

// 选择那天进行训练
function handleSelectWorkout(idx) {
  currentComponent.value = 3;
  selectedWorkout.value = idx;
}

// 把训练计划保存到本地，表示今天的训练完成
function handleSaveWorkout() {
  localStorage.setItem("workouts", JSON.stringify(data.value));
  currentComponent.value = 2;
  selectedWorkout.value = -1;
}

// 重置计划
function handleResetPlan(){
  currentComponent.value = 2;
  selectedWorkout.value = -1;
  data.value = defaultData
  localStorage.removeItem("workouts");
}
onMounted(()=>{
  if(!localStorage) return
  if(localStorage.getItem("workouts")){
    data.value = JSON.parse(localStorage.getItem("workouts")) || defaultData;
    
  }
})
</script>

<template>
  <Layout :handleChangeDispay="handleChangeDispay">
    <WelcomeVue
      :handleChangeDispay="handleChangeDispay"
      v-if="currentComponent === 1"
    ></WelcomeVue>
    <DashboardVue
      :handleResetPlan="handleResetPlan"
      :firstIncompleteWorkoutIndex="firstIncompleteWorkoutIndex"
      :handleSelectWorkout="handleSelectWorkout"
      v-if="currentComponent === 2"
    ></DashboardVue>
    <Workout
      :isWorkoutComplete="isWorkoutComplete"
      :handleSaveWorkout="handleSaveWorkout"
      :data="data"
      :selectedWorkout="selectedWorkout"
      v-if="workoutProgram?.[selectedWorkout]"
    ></Workout>
  </Layout>
</template>

<style scoped>
</style>
