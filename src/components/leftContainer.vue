<template>
  <div class="left">
    <div class="container">
      <p class="title">Your Result</p>
      <div class="score">
        <p class="number">{{ average }}</p>
        <p class="total">of 100</p>
      </div>
      <div class="texts">
        <p class="status">Great</p>
        <p class="text">You scored higher than 65% of the people who have taken these tests.</p>
      </div>
    </div>
  </div>
</template>

<script lang="ts" setup>
import data from '@/assets/data.json'
import{ref,computed} from 'vue'
const datalist = ref([...data])
const average = computed(()=>{
  const sum = datalist.value.reduce((sum,item)=>sum + item.score,0)
  return Math.round(sum / datalist.value.length)
})

</script>

<style scoped>
*{
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
.left {
  background: linear-gradient(180deg, #7755ff 0%, #2f2ce9 100%);
  width: 368px;
  height: 512px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 32px;
}
.container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 32px;
  width: 260px;
  height: 422px;
}
.title {
  font-size: 24px;
  line-height: 1.3;
  font-weight: 700;
  color: #cac9ff;
}
.score {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 4px;
  background: linear-gradient(180deg,#4d21c9 0%,#2521c9 100%);
  border-radius: 50%;
  width: 200px;
  height: 200px;
}
.number{
  /* background-color: #fff; */
  color: white;
  font-size: 72px;
  line-height: 1;
  font-weight: 800;
}
.total{
  color: #cac9ff;
  font-size: 18px;
  line-height: 1.3;
  font-weight: 700;
}
.texts {
  width: 260px;
  height: 167px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 16px;
}
.status {
  font-size: 32px;
  line-height: 1.3;
  font-weight: 700;
  color: #fff;
}
.text{
  text-align: center;
  color: #cac9ff;
  font-size: 18px;
  line-height: 1.3;
  font-weight: 400;
}
</style>
