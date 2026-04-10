<script setup>

</script>
<template>
 <header class="relative w-full h-[350px] bg-gray-600">
    
   <div class="absolute inset-0">
      <img 
        :src="gambarBackground" 
        alt="Background" 
        class="w-full h-full object-cover object-center  transition-all duration-1000 ease-in-out" 
      />
    </div>

    <div class="absolute inset-0 bg-gradient-to-b from-transparent via-gray-900/60 to-gray-900"></div>

    <nav class="relative z-10 flex flex-col items-center justify-end h-full pb-6 px-6 text-white">

      <img :src="itemNavbar.logo" alt="logo" class="w-50 h-50  object-contain">

      <ul class="flex flex-col items-center gap-4 text-sm font-medium w-full max-w-sm">
        <li class="w-full border-b border-gray-700 pb-2 text-center">
          <a :href="itemNavbar.masuk" class="text-gray-300 hover:text-white transition-colors">Sign in</a>
        </li>
        <li class="w-full border-b border-gray-700 pb-2 text-center">
          <a :href="itemNavbar.daftar" class="text-gray-300 hover:text-white transition-colors">Create account</a>
        </li>
        <li class="w-full pb-2 text-center">
          <a :href="itemNavbar.tour" class="text-gray-300 hover:text-white transition-colors">Open tour</a>
        </li>
      </ul> 
    </nav>
    
  </header>

  
</template>

<script>
import background2 from '../assets/cinderella.jpeg';
import background3 from '../assets/alice.jpeg';
import background4 from '../assets/maleficent.jpeg';
import background5 from '../assets/background5.jpeg';
export default{
  data () {
    return {
      daftarGambar: [
          background2,
          background3,
          background4,
          background5,
      ],
      itemNavbar: {
        logo: 'https://images-wixmp-ed30a86b8c4ca887773594c2.wixmp.com/f/38dc384a-d9ba-495c-bdb4-57d7f49f35ab/dfut4gj-9a14d03b-271d-4b02-b2fc-0bb7bcc49044.png?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1cm46YXBwOjdlMGQxODg5ODIyNjQzNzNhNWYwZDQxNWVhMGQyNmUwIiwiaXNzIjoidXJuOmFwcDo3ZTBkMTg4OTgyMjY0MzczYTVmMGQ0MTVlYTBkMjZlMCIsIm9iaiI6W1t7InBhdGgiOiJcL2ZcLzM4ZGMzODRhLWQ5YmEtNDk1Yy1iZGI0LTU3ZDdmNDlmMzVhYlwvZGZ1dDRnai05YTE0ZDAzYi0yNzFkLTRiMDItYjJmYy0wYmI3YmNjNDkwNDQucG5nIn1dXSwiYXVkIjpbInVybjpzZXJ2aWNlOmZpbGUuZG93bmxvYWQiXX0.CvOW3Pi6DTqWauFaxmmRiPP2GLA3OrlGnSdEwlOTWGw',
        daftar: '#',
        tour: '#',
        masuk: '#',
      },
      indexGambar: 0,
      timer: null
      }
  
    },
    computed: {
      gambarBackground() {
        return this.daftarGambar[this.indexGambar];
      }
    },
    mounted() {
      this.timer = setInterval(() => {
        this.indexGambar = (this.indexGambar + 1) % this.daftarGambar.length;
      }, 3000);
    },
    beforeUnmount() {
      clearInterval(this.timer);
    } 
  }
</script>