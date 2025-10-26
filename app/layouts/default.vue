<template>

    <header class="w-full h-[70px] flex items-center">
      <div class="w-14 h-14 rounded-full bg-[#C4C4C4] ml-4"></div>
      <NuxtLink to="/" class="w-32 h-[70px] bg-[#D5D5D5] flex items-center justify-center ml-[800px] cursor-pointer">Home</NuxtLink>
      <NuxtLink to="/about" class="ml-8 cursor-pointer">About</NuxtLink>
      <NuxtLink to="/news" class="ml-8 cursor-pointer">News</NuxtLink>
    </header>


    <main>
        <slot />
    </main>


    <footer class="w-full h-[70px] flex items-center">
      <div class="w-14 h-14 rounded-full bg-[#C4C4C4] ml-4"></div>
      <div class="w-14 h-14 rounded-full bg-[#C4C4C4] ml-4"></div>
      <div class="w-14 h-14 rounded-full bg-[#C4C4C4] ml-4"></div>
      <p class="text-xl ml-[630px]">@ 2022  Ar Filters Majito - Maria José Mercau</p>
    </footer>

</template>