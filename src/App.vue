<script setup>
import Navbar from './components/Navbar.vue';
import Sidebar from './components/Sidebar.vue';
import Contents from './components/Contents.vue';

</script>

<template>
  <div class="relative min-h-screen bg-[#060b19] flex">
    
    <Sidebar />

    <main class="flex-1 ml-72 w-full">
      
      <Navbar />

      <div class="p-8">
        <Contents /> </div>
      
    </main>

  </div>
</template>

<style scoped></style>