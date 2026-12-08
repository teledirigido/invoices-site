<template>
  <ul class="list pb-2">
    <slot />
  </ul>
</template>
<style>
.list:has(+ h2) {
  padding-bottom: 0;
}
</style>
