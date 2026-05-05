<script setup>
import profile1 from '../assets/images-fylo/profile-1.jpg'
import profile2 from '../assets/images-fylo/profile-2.jpg'
import profile3 from '../assets/images-fylo/profile-3.jpg'
import bgQuotes from '../assets/images-fylo/bg-quotes.png'

const testimonials = [
  {
    id: 1,
    text: "Fylo has improved our team productivity by an order of magnitude. Since making the switch our team has become a well-oiled collaboration machine.",
    name: "Satish Patel",
    role: "Founder & CEO, Huddle",
    image: profile1
  },
  {
    id: 2,
    text: "Fylo has improved our team productivity by an order of magnitude. Since making the switch our team has become a well-oiled collaboration machine.",
    name: "Bruce McKenzie",
    role: "Founder & CEO, Huddle",
    image: profile2
  },
  {
    id: 3,
    text: "Fylo has improved our team productivity by an order of magnitude. Since making the switch our team has become a well-oiled collaboration machine.",
    name: "Eva Boyd",
    role: "Founder & CEO, Huddle",
    image: profile3
  }
]
</script>

<template>
  <section id="testimonials" class="container mx-auto px-6 py-20 relative">
    
    <img 
      :src="bgQuotes" 
      alt="quotes icon" 
      class="absolute left-8 -top-2 w-10 md:left-6 md:-top-8 md:w-16 z-0"
    />

    <div class="grid grid-cols-1 md:grid-cols-3 gap-10 relative z-10">
      
      <div 
        v-for="testimonial in testimonials" 
        :key="testimonial.id" 
        class="bg-gray-100 dark:bg-[#202a3c] rounded-lg p-8 md:p-10 flex flex-col transition-colors duration-300"
      >
        <p class="text-black dark:text-white text-md mb-6">
          {{ testimonial.text }}
        </p>
        
        <div class="flex items-center gap-4 mt-auto">
          <img 
            :src="testimonial.image" 
            :alt="testimonial.name" 
            class="w-10 h-10 rounded-full object-cover"
          />
          <div>
            <h4 class="font-bold text-sm text-black dark:text-white">{{ testimonial.name }}</h4>
            <p class="text-xs text-black dark:text-white">{{ testimonial.role }}</p>
          </div>
        </div>

      </div>

    </div>
  </section>
</template>

<style scoped></style>