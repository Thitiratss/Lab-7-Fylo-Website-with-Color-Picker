<script setup>
import illustrationIntro from "../assets/images-fylo/illustration-intro.png"
</script>

<template>
    <section class="container mx-auto pt-10 pb-25 md:pb-35 px-6 text-center">
        <div class="flex justify-center">
            <img :src="illustrationIntro" alt="illustrationIntro" class="w-full max-w-md md:max-w-xl">
        </div>

        <div class="max-w-3xl mx-auto space-y-7 relative z-10">
            <h1 class="text-2xl md:text-3xl font-bold dark:text-white text-balance">All your files in one secure
                location, accessible anywhere.</h1>
            <p class="text-balance not-only-of-type:text-sm md:text-lg text-black dark:text-white mb-8 px-4 md:px-16 ">
                Fylo stores all your most important files in one secure location.
                Access them wherever you need, share and collaborate with friends,
                family, and co-workers.
            </p>
            <button
                class="bg-accent-cyan hover:bg-accent-cyan/90 transition hover:-translate-y-1 duration-200 text-black dark:text-white font-bold py-3 px-13 rounded-full focus:outline-none">
                Get Started
            </button>
        </div>
    </section>

</template>

<style scoped></style>