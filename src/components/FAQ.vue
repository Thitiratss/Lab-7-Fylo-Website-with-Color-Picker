<script setup>
import { ref } from 'vue'

const faqs = ref([
    {
        id: 1,
        question: "What is Bookmark?",
        answer: "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce tincidunt justo eget ultricies fringilla. Phasellus blandit ipsum quis quam ornare mattis.",
        isOpen: false
    },
    {
        id: 2,
        question: "How can I request a new browser?",
        answer: "Vivamus luctus eros aliquet convallis ultricies. Mauris volutpat dictum ultricies. Aliquam id diam arcu.",
        isOpen: false
    },
    {
        id: 3,
        question: "Is there a mobile app?",
        answer: "Sed vulputate elit et lorem lacinia, eget pellentesque vulputate. Quisque aliquet dictum tortor, et iaculis est commodo dignissim.",
        isOpen: false
    },
    {
        id: 4,
        question: "What about other Chromium browsers?",
        answer: "Integer tristique condimentum semper. Nulla facilisi. Praesent vestibulum elit vitae risus varius, vel cursus nisl feugiat.",
        isOpen: false
    }
])

const toggleFaq = (index) => {
    faqs.value[index].isOpen = !faqs.value[index].isOpen
}
</script>

<template>
    <section id="faq" class="container mx-auto px-6 py-20">

        <div class="max-w-2xl mx-auto text-center mb-12">
            <h2 class="text-3xl font-bold text-black dark:text-white mb-6">
                Frequently Asked Questions
            </h2>
            <p class="text-black dark:text-white text-balance text-sm md:text-lg">
                Here are some of our FAQs. If you have any other questions you'd like answered please feel free to email
                us.
            </p>
        </div>

        <div class="max-w-2xl mx-auto">

            <div v-for="(faq, index) in faqs" :key="faq.id" class="border-b border-black dark:border-white py-4">

                <button @click="toggleFaq(index)" :aria-expanded="faq.isOpen"
                    class="flex justify-between items-center w-full text-left group">
                    <span class="text-gray-800 dark:text-gray-200 group-hover:text-cyan-400 transition-colors md:text-md">
                        {{ faq.question }}
                    </span>

                    <svg :class="{ 'rotate-180 text-cyan-400': faq.isOpen, 'text-black dark:text-white': !faq.isOpen }"
                        class="w-4 h-4 transition-transform duration-300" fill="none" stroke="currentColor"
                        viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path>
                    </svg>
                </button>

                <div v-show="faq.isOpen"
                    class="mt-4 text-gray-700 dark:text-gray-400 text-sm text-left">
                    {{ faq.answer }}
                </div>

            </div>

        </div>
    </section>
</template>

<style scoped></style>