<script setup>
import illustrationProductive from "../assets/images-fylo/illustration-stay-productive.png"
</script>

<template>
    <section class="container mx-auto px-6 py-16 md:py-24">
        <div class="flex flex-col md:flex-row items-center gap-12 md:gap-20">
            <div class="w-full md:w-1/2 flex justify-center">
                <img :src="illustrationProductive" alt="illustrationProductive" class="w-full max-w-md ">
            </div>

            <div class="w-full md:w-1/2 text-left">
                <h2 class="text-3xl md:text-4xl font-bold dark:text-white mb-6 text-balance">Stay productive,<br>
                    wherever
                    you are</h2>
                <div class="space-y-4 text-black dark:text-white mb-6 text-sm md:text-base text-balance">
                    <p>
                        Never let location be an issue when accessing your files. Fylo has you
                        covered for all of your file storage needs.
                    </p>
                    <p>
                        Securely share files and folders with friends, family and colleagues for
                        live collaboration. No email attachments required.
                    </p>
                </div>
                <a href="#"
                    class="inline-flex items-center gap-2 text-black dark:text-white border-b border-black dark:border-none pb-1 hover:text-cyan-300 hover:border-cyan-300 transition-colors duration-200">
                    See how Fylo works
                    <img src="@/assets/images-fylo/icon-arrow.svg" alt="arrow" class="w-5 h-5" />
                </a>
            </div>
        </div>
    </section>
</template>

<style scoped></style>