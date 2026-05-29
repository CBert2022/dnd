<script setup>
const props = defineProps(["foo"]);

console.log(props.foo);
</script>

<template>
  <section id="center">
    <div class="flex justify-center items-center flex-col">
      <h1>Hello Nerds!</h1>
      <h2>Let's play some DnD!</h2>
    </div>
  </section>
</template>
