<template>
  <aside class="fixed top-0 left-0 w-72 h-screen bg-[#0a1128]/95 backdrop-blur-xl text-white z-40 border-r border-white/10 shadow-[10px_0_30px_rgba(0,0,0,0.5)] flex flex-col">
    
    <div class="pt-10 pb-6 flex flex-col items-center relative">
      <svg class="w-10 h-10 text-white/80 mb-3" fill="currentColor" viewBox="0 0 24 24">
        <path d="M12 2l-3 6h-2l-2 12h14l-2-12h-2l-3-6zm-4 18H6l1.5-9h1L7 11h2v9zm8 0h-2v-9h2l-1-2h1l1.5 9z" />
      </svg>
      <h2 class="text-[10px] tracking-[0.2em] text-gray-400 font-semibold uppercase">Menu Utama</h2>
    </div>

    <ul class="flex-1 px-4 py-2 space-y-2 overflow-y-auto">
      <li v-for="(item, index) in menuSidebar" :key="index">
        <a 
          :href="item.link" 
          @click="menuAktif = item.id"
          class="flex items-center gap-4 px-4 py-3 rounded-2xl transition-all duration-300 cursor-pointer"
          :class="item.id === menuAktif 
            ? 'bg-blue-400/20 border border-blue-400/40 text-white shadow-[inset_0_0_15px_rgba(59,130,246,0.15)]' 
            : 'text-gray-400 hover:text-white hover:bg-white/5 border border-transparent'"
        >
          <span class="w-6 h-6 flex items-center justify-center" v-html="item.icon"></span>
          <span class="font-medium text-sm tracking-wide">{{ item.nama }}</span>
        </a>
      </li>
    </ul>

    <div class="p-6 mt-auto">
      <a href="#" class="flex items-center gap-4 px-4 py-2 text-gray-400 hover:text-white transition-colors group">
        <div class="w-8 h-8 rounded-full bg-gradient-to-tr from-blue-500 to-cyan-400 flex items-center justify-center text-white font-bold text-xs shadow-lg group-hover:scale-110 transition-transform">
          M
        </div>
        <span class="font-medium text-sm tracking-wide">Profil Saya</span>
      </a>
    </div>
  </aside>
</template>

<script>
export default {
  data() {
    return {
      menuAktif: 'koleksi', 
      menuSidebar: [
        { 
          id: 'beranda', 
          nama: 'Beranda Utama', 
          link: '#', 
          icon: '<svg fill="currentColor" viewBox="0 0 24 24"><path d="M10 20v-6h4v6h5v-8h3L12 3 2 12h3v8z"/></svg>' 
        },
        { 
          id: 'koleksi', 
          nama: 'Koleksi Film', 
          link: '#', 
          icon: '<svg fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M7 4v16M17 4v16M3 8h4m10 0h4M3 12h18M3 16h4m10 0h4M4 20h16a1 1 0 001-1V5a1 1 0 00-1-1H4a1 1 0 00-1 1v14a1 1 0 001 1z"/></svg>' 
        },
        { 
          id: 'karakter', 
          nama: 'Karakter Favorit', 
          link: '#', 
          icon: '<svg fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M11.049 2.927c.3-.921 1.603-.921 1.902 0l1.519 4.674a1 1 0 00.95.69h4.915c.969 0 1.371 1.24.588 1.81l-3.976 2.888a1 1 0 00-.363 1.118l1.518 4.674c.3.922-.755 1.688-1.538 1.118l-3.976-2.888a1 1 0 00-1.176 0l-3.976 2.888c-.783.57-1.838-.197-1.538-1.118l1.518-4.674a1 1 0 00-.363-1.118l-3.976-2.888c-.784-.57-.38-1.81.588-1.81h4.914a1 1 0 00.951-.69l1.519-4.674z"/></svg>' 
        }
      ]
    }
  }
}
</script>