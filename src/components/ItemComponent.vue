<script setup>
const defineProps = defineProps(["title"]);
// eslint-disable-next-line no-undef
defineEmits(["delete"]);
</script>

<template>
<div class="list">
  <p>{{title}}</p>
  <button @click="$emit('delete', title)">删除</button>
</div>
</template>

<style scoped>
.list{
  width: 100%;
  height: 40px;
  display: flex;
  flex-direction: row;
  background-color: white;
  margin: 10px;

}
button{
  color: white;
  background-color: red;
  border: 0;
  border-radius: 10px;
  width: 90px;
  height: 40px;
  margin-left: 10px;
}
p{
  flex: 1;
  text-align: left;
  margin: 0;
}
</style>