<script setup lang="ts">
import { ref } from 'vue';
import { UnsurKimia, fullPeriodicTable } from './data/data';

const getKategoriColor = (kategori: string) => {
  const map: Record<string, string> = {
    'Logam Alkali': 'bg-red-500 hover:bg-red-400',
    'Logam Alkali Tanah': 'bg-orange-500 hover:bg-orange-400',
    'Logam Transisi': 'bg-yellow-500 hover:bg-yellow-400 text-black',
    'Lantanida': 'bg-pink-400 hover:bg-pink-300 text-black',
    'Aktinida': 'bg-rose-600 hover:bg-rose-500',
    'Logam Pasca-Transisi': 'bg-green-400 hover:bg-green-300 text-black',
    'Metaloid': 'bg-teal-500 hover:bg-teal-400 text-black',
    'Non-logam Reaktif': 'bg-blue-400 hover:bg-blue-300 text-black',
    'Halogen': 'bg-blue-600 hover:bg-blue-500',
    'Gas Mulia': 'bg-purple-600 hover:bg-purple-500',
  };
  return map[kategori] || 'bg-gray-500';
};

const selectedElement = ref<UnsurKimia | null>(null);

const showDetail = (el: UnsurKimia) => {
  selectedElement.value = el;
};
</script>

<template>
  <div class="min-h-screen bg-gray-950 p-6 text-white font-sans">
    <header class="mb-8 text-center">
      <h1
        class="text-4xl font-extrabold tracking-tight text-transparent bg-clip-text bg-gradient-to-r from-blue-400 to-purple-500">
        Interactive Periodic Table
      </h1>
      <p class="text-gray-400 mt-2">Daftar 118 Unsur Kimia Alam Semesta</p>
    </header>

    <div class="grid grid-cols-18 gap-1 md:gap-2 max-w-7xl mx-auto overflow-x-auto pb-8">
      <div v-for="el in fullPeriodicTable" :key="el.nomorAtom" @click="showDetail(el)"
        :title="`${el.nama} (${el.namaInggris})`" :style="{ gridColumn: el.x, gridRow: el.y }" :class="[
          getKategoriColor(el.kategori),
          'aspect-square flex flex-col items-center justify-center rounded shadow-md cursor-pointer transition-all duration-200 hover:scale-110 hover:z-10'
        ]">
        <span class="text-[8px] md:text-[10px] font-mono opacity-80">{{ el.nomorAtom }}</span>
        <span class="text-sm md:text-xl font-bold">{{ el.kode }}</span>
        <span class="text-[6px] md:text-[8px] uppercase tracking-tighter truncate w-full text-center px-1">
          {{ el.nama }}
        </span>
      </div>
    </div>

    <Transition name="fade">
      <div v-if="selectedElement"
        class="fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/80 backdrop-blur-sm"
        @click.self="selectedElement = null">
        <div class="bg-gray-900 border border-gray-700 p-8 rounded-2xl max-w-md w-full shadow-2xl relative">
          <button @click="selectedElement = null"
            class="absolute top-4 right-4 text-gray-400 hover:text-white text-3xl leading-none">
            &times;
          </button>

          <div
            :class="['w-20 h-20 rounded-xl flex items-center justify-center text-4xl font-bold mb-5', getKategoriColor(selectedElement.kategori)]">
            {{ selectedElement.kode }}
          </div>

          <h2 class="text-3xl font-bold leading-tight">{{ selectedElement.nama }}</h2>
          <h3 class="text-lg text-gray-400 italic mb-2">{{ selectedElement.namaInggris }}</h3>

          <p class="text-blue-400 font-semibold mb-5">{{ selectedElement.kategori }}</p>

          <div class="grid grid-cols-2 gap-4 mb-6 text-sm">
            <div class="bg-gray-800 p-4 rounded-xl border border-gray-700/50">
              <p class="text-gray-400 text-xs uppercase tracking-wider mb-1">Nomor Atom</p>
              <p class="text-2xl font-mono text-white">{{ selectedElement.nomorAtom }}</p>
            </div>
            <div class="bg-gray-800 p-4 rounded-xl border border-gray-700/50">
              <p class="text-gray-400 text-xs uppercase tracking-wider mb-1">Massa Atom</p>
              <p class="text-2xl font-mono text-white">{{ selectedElement.massaAtom }}</p>
            </div>
          </div>

          <div class="bg-gray-800/50 p-4 rounded-xl border border-gray-700/50">
            <p class="text-gray-300 leading-relaxed italic">
              "{{ selectedElement.penjelasan }}"
            </p>
          </div>
        </div>
      </div>
    </Transition>
  </div>
</template>

<style scoped>
.grid-cols-18 {
  grid-template-columns: repeat(18, minmax(0, 1fr));
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>