<template>
  <div class="right">
    <div class="container">
      <h2 class="title">Summary</h2>
      <div class="list">
        <div class="item" v-for="(item,index) in datalist" :key="index">
          <div class="icon">
            <img :src="item.icon" alt="">
          </div>
          <p class="name">{{item.category}}</p>
          <p class="score"><span>{{item.score}}</span> / 100</p>
        </div>
      </div>
      <button class="btn">Continue</button>
    </div>
  </div>
</template>

<script lang="ts" setup>
import data from '@/assets/data.json'
import{ref} from 'vue'
import iconReaction from '@/assets/images/icon-reaction.svg'
import iconMemory from '@/assets/images/icon-memory.svg'
import iconVerbal from '@/assets/images/icon-verbal.svg'
import iconVisual from '@/assets/images/icon-visual.svg'

const iconMap: Record<string, string> = {
  Reaction: iconReaction,
  Memory: iconMemory,
  Verbal: iconVerbal,
  Visual: iconVisual,
}

const datalist = ref(
  data.map((item) => ({
    ...item,
    icon: iconMap[item.category] ?? '',
  })),
)
</script>

<style scoped>
.right {
  width: 368px;
  height: 512px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.container {
  width: 288px;
  display: flex;
  flex-direction: column;
  gap: 32px;
}

.title,
.name,
.score {
  margin: 0;
}

.title {
  font-size: 24px;
  line-height: 1.3;
  font-weight: 700;
  color: #303b59;
}

.list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.item {
  display: grid;
  grid-template-columns: 20px 1fr auto;
  align-items: center;
  column-gap: 12px;
  height: 56px;
  padding: 0 16px;
  border-radius: 12px;
}

.item:nth-child(1) {
  background-color: rgba(255, 85, 85, 0.05);
}

.item:nth-child(1) .name {
  color: #ff5555;
}

.item:nth-child(2) {
  background-color: rgba(255, 178, 30, 0.05);
}

.item:nth-child(2) .name {
  color: #ffb21e;
}

.item:nth-child(3) {
  background-color: rgba(0, 187, 143, 0.05);
}

.item:nth-child(3) .name {
  color: #00bb8f;
}

.item:nth-child(4) {
  background-color: rgba(17, 37, 214, 0.05);
}

.item:nth-child(4) .name {
  color: #1125d6;
}

.icon {
  width: 20px;
  height: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.icon img {
  display: block;
  width: 20px;
  height: 20px;
}

.name,
.score {
  font-size: 18px;
  line-height: 1.3;
}

.name {
  font-weight: 500;
}

.score {
  font-weight: 700;
  color: rgba(48, 59, 89, 0.5);
}

.score span {
  color: #303b59;
}

.btn {
  width: 288px;
  height: 56px;
  border: 0;
  border-radius: 128px;
  background-color: #303b59;
  font-size: 18px;
  line-height: 1.3;
  font-weight: 700;
  color: #fff;
  cursor: pointer;
  transition: background 0.2s ease;
}

.btn:hover {
  background: linear-gradient(180deg, #7755ff 0%, #2f2ce9 100%);
}

</style>
