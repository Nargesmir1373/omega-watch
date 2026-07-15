<script  setup>
import logo from '@/assets/img/Omega_Logo-square.png'
</script>

<template>
  <header class="absolute top-0 left-0 w-full z-20">
    <div class="top-bar flex justify-between items-center  px-8 h-12  text-white">
      <div class="left-bar flex gap-5">
        <a href="#"
           class=" no-underline  text-white text-xs uppercase tracking-wide font-size 14"
           >
          FIND A BOUTIQUE
        </a>
        <a href="#"
        class=" no-underline  text-white text-xs uppercase tracking-wide "
        >CONTACT US</a>
      </div>
      <div class="right-bar flex items-center gap-5">
        <a href="#">
          <svg
            xmlns="http://www.w3.org/2000/svg"
            width="22"
            height="22"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="1.7"
            stroke-linecap="round"
            stroke-linejoin="round"
          >
            <circle cx="11" cy="11" r="7"></circle>
            <line x1="21" y1="21" x2="16.65" y2="16.65"></line>
          </svg>
        </a>
        <a href="#">
          <svg
            xmlns="http://www.w3.org/2000/svg"
            width="22"
            height="22"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="1.7"
            stroke-linecap="round"
            stroke-linejoin="round"
          >
            <path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78L12 21.23l8.84-8.84a5.5 5.5 0 0 0 0-7.78z"></path>
          </svg>
        </a>
        <a href="#">
          <svg
            xmlns="http://www.w3.org/2000/svg"
            width="22"
            height="22"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="1.7"
            stroke-linecap="round"
            stroke-linejoin="round"
          >
            <path d="M20 21a8 8 0 0 0-16 0"></path>
            <circle cx="12" cy="7" r="4"></circle>
          </svg>
        </a>

      </div>
    </div>

    <div class="main-bar flex flex-col items-center  pt-0 pb-0 text-white">
      <div class="logo m-0 p-0">
        <img :src="logo" alt="logo" class="w-17 -mt-13 block" />
        </div>
        <nav class="flex gap-10">
          <a href="#">WATCH</a>
          <a href="#">ACCESSORIES</a>
          <a href="#">GIFTS</a>
          <a href="#">SERVICES</a>
          <a href="#">WORLD OF OMEGA</a>
        </nav>
      </div>

  </header>
</template>

<style scoped>

</style>
