<template>
  <footer
    v-if="$slidev.nav.currentLayout !== 'cover'"
    class="absolute bottom-0 left-0 right-0 px-8 py-3 grid grid-cols-3 items-center text-xs text-gray-500 dark:text-gray-400"
  >
    <span class="text-left">Bogni Francesco - Dalla Betta Davide</span>
    <span class="text-center">University of Trento</span>
    <span class="text-right">{{ $slidev.nav.currentPage }} / {{ $slidev.nav.total }}</span>
  </footer>
</template>
