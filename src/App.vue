<template>
  <div class="app">
  <div class="left"></div>
  <div class="content">
    <h1>本周待办事项</h1>
    <div class="list">
      <ItemComponent v-for="item in arr" :title ="item.content" :key="item.id" @delete="handleDelete"></ItemComponent>
    </div>
    <div class="add_content">
      <input type="text" v-model="message">
      <button class="add_button" @click="on_button_clicked">添加</button>
    </div>
  </div>
  <div class="right"></div>
  </div>
</template>

<script setup>
import {ref} from "vue";
import ItemComponent from "./components/ItemComponent";

const message = ref('');
let arr = ref([]);
let idCounter = 1;
function on_button_clicked() {
  if (message.value.trim()) {
    arr.value.push({
      id: idCounter++,
      content: message.value
    });
    message.value = '';
  }
}
function handleDelete(content) {
  arr.value = arr.value.filter(item => item.content !== content);
}



</script>

<style>

.app{
  display: flex;
  flex-direction: row;


}
.content{
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  background: linear-gradient(315deg, #456789 25%, #647eff);
  border-radius: 15px;
  border-width: 2px;
  border-style: solid;
}
.left ,.right{
  flex: 1;
}
.add_button{
  background-color: dodgerblue;
  border: 0px;
  color: white;
  border-radius: 10px;
  width: 90px;
  height: 40px;
  margin-left: 10px;
}
.add_content{
  display: flex;
  flex-direction: row;
}

input{
  border-color: dodgerblue;
  border-radius: 6px;
}

.list{
  height: 400px;
  width: 100%;
  overflow-y: scroll;
  overflow-x: hidden;
}

</style>
