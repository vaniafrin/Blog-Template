<template>
  <div class="mt-4">
    <h2 class="text-2xl font-bold text-white mb-6 tracking-wide px-2">Rekomendasi Spesial</h2>

    <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 gap-6 px-2">
      
      <div 
        v-for="(film, index) in daftarFilm" 
        :key="index"
        class="group relative rounded-xl overflow-hidden cursor-pointer shadow-lg hover:shadow-2xl hover:shadow-blue-500/40 transition-all duration-300 transform hover:-translate-y-2"
      >
        <img 
          :src="film.poster" 
          :alt="film.judul" 
          class="w-full aspect-[2/3] object-cover transition-transform duration-500 group-hover:scale-110"
        />
        
        <div class="absolute inset-0 bg-gradient-to-t from-black/90 via-black/40 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex flex-col justify-end p-4">
          <h4 class="text-white font-bold text-base tracking-wide">{{ film.judul }}</h4>
          <p class="text-blue-400 text-xs mt-1 font-medium">{{ film.genre }}</p>
        </div>
      </div>

    </div>
  </div>
</template>

<script>
import cover1 from '../assets/moana.jpg';
import cover2 from '../assets/mulan.jpg';
import cover3 from '../assets/lion-king.jpg';
import cover4 from '../assets/star-wars.jpg';
import cover5 from '../assets/zootopia.jpg';
import cover6 from '../assets/cinderella-1.jpg';
import cover7 from '../assets/maleficent.jpg';
import cover8 from '../assets/aladdin.jpg';
export default {
  data() {
    return {
      daftarFilm: [
        { 
          judul: 'Moana', 
          genre: 'Animasi, Petualangan', 
          poster: cover1 
        },
        { 
          judul: 'Mulan', 
          genre: 'Action, Drama', 
          poster: cover2 
        },
        { 
          judul: 'The Lion King', 
          genre: 'Animasi, Keluarga', 
          poster: cover3 
        },
        { 
          judul: 'Star Wars: A New Hope', 
          genre: 'Sci-Fi, Petualangan', 
          poster: cover4 
        },
        { 
          judul: 'Zootopia', 
          genre: 'Animasi, Komedi', 
          poster: cover5 
        },
        { 
          judul: 'Cinderella', 
          genre: 'Fantasi, Keluarga', 
          poster: cover6 
        },
        { 
          judul: 'Maleficent', 
          genre: 'Fantasi, Action', 
          poster: cover7 
        },
        { 
          judul: 'Aladdin', 
          genre: 'Animasi, Musikal', 
          poster: cover8 
        }
      ]
    }
  }
}
</script>