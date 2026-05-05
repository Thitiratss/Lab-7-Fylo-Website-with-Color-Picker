<script setup>
import iconAccess from '../assets/images-fylo/icon-access-anywhere.svg'
import iconSecurity from '../assets/images-fylo/icon-security.svg'
import iconCollaboration from '../assets/images-fylo/icon-collaboration.svg'
import iconAnyFile from '../assets/images-fylo/icon-any-file.svg'
import bgCurvyLight from '../assets/images-fylo/bg-curvy-light-mode.svg'
import bgCurvyDark from '../assets/images-fylo/bg-curvy-dark-mode.svg'

const features = [
    {
        id: 1,
        icon: iconAccess,
        title: 'Access your files from anywhere',
        description: 'The ability to use a smartphone, tablet, or computer to access your account means your files follow you everywhere.'
    },
    {
        id: 2,
        icon: iconSecurity,
        title: 'Security you can trust',
        description: '2-factor authentication and user-controlled encryption are just a couple of the security features we allow to help secure your files.'
    },
    {
        id: 3,
        icon: iconCollaboration,
        title: 'Real-time collaboration',
        description: 'Securely share files and folders with friends, family, and colleagues for live collaboration. No email attachments required.'
    },
    {
        id: 4,
        icon: iconAnyFile,
        title: 'Any file, anywhere',
        description: 'Whether you\'re sharing holidays photos or work documents, Fylo has you covered allowing for all file types to be securely stored and shared.'
    }
]
</script>

<template>
    <section id="features" class="relative bg-gray-50 dark:bg-[#181f2a] md:mt-[150px] pt-10 px-6 pb-20 text-center">
        
        <div class="absolute top-0 left-0 w-full -translate-y-full">
            <img :src="bgCurvyLight" class="w-full dark:hidden" alt="background curve light" />
            <img :src="bgCurvyDark" class="w-full hidden dark:block" alt="background curve dark" />
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-16 max-w-4xl mx-auto text-center text-balance relative z-10">
            <div v-for="feature in features" :key="feature.id" class="flex flex-col items-center">
                <img :src="feature.icon" :alt="feature.title" class="h-20 w-auto mb-8 object-contain">
                <h3 class="text-xl font-bold text-black dark:text-white mb-4">{{ feature.title }}</h3>
                <p class="text-sm md:text-base text-black dark:text-white">{{ feature.description }}</p>
            </div>
        </div>
    </section>
</template>

<style scoped></style>