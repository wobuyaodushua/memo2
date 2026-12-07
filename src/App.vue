<script setup>
import { ref } from 'vue'        // ← 删掉 unpkg 那个 URL
const str = ref('')
const list = ref([])
function add()
 { 
  if (!str.value.trim()) return
  list.value.push({ id: Date.now(), name: str.value, done: false })
  console.log(str.value)
  str.value = ''
}
function del(item) { 
  list.value = list.value.filter(i => i.id !== item.id)
}

</script>

<template>
  <div class="container">
    <h1>这是一个备忘录</h1>
    <div class="input-container">
      <input v-model="str" type="text" />
      <button @click="add" class="button">添加</button>
    </div>
    <div class="memo-item" v-for="item in list" >
  <div class="memo-text " :class="{ false: item.done }">
    <input type="checkbox" v-model="item.done" />
    <div>{{ item.name }}</div>
   </div>
  <button @click="del(item)" class="button2":class="{ false: item.done }">删除</button>
 
</div>
  </div>
</template>

<style scoped>
h1 { text-align: center; }
input { padding: 5px; margin-right: 10px; border: none; border-radius: 5px; outline: none; flex: 1; }
.button { padding: 5px 10px; border: none; order: 1; background-color: #4CAF50; border-radius: 5px; cursor: pointer; }
body {
  margin: 0;
}

.container {
  width: 98%;
  min-height: 500px;
  margin: 0 auto;
  padding: 20px;
  box-sizing: border-box;
  border-radius: 5px;
  background-color: rgb(167, 214, 13);
}
.input-container
 { 
  display: flex; 
  align-items: center; 
  background-color: #f0f0f0; 
  border-radius: 5px; 
}
.memo-item 
{ 
  display: flex; 
  justify-content: space-between; 
  align-items: center; 
  border-bottom: 1px solid #ccc; 
  padding: 0px 100px; 
  margin: 0; 
}
.memo-text 
{ display: flex; 
  align-items: center;
 }
.false 
{ 
  text-decoration: line-through; 
  color: #999; 
  }
.button2 {
  padding: 5px 10px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  background: transparent;
}
</style> 

