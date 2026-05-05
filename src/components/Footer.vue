<template>
    <!-- กำหนดสีพื้นหลังเข้มและ Padding ให้รองรับกล่อง Early Access -->
    <footer class="bg-[#0c1524] text-white pt-48 pb-12 px-8 transition-colors duration-300">
        <div class="container mx-auto">

            <div class="grid grid-cols-1 md:grid-cols-4 gap-12 text-left">

                <div class="space-y-6">
                    <div class="flex items-center gap-4">
                        <img src="../assets/images-fylo/icon-phone.svg" alt="" class="w-5" />
                        <p class="text-sm">+1-543-123-4567</p>
                    </div>
                    <div class="flex items-center gap-4">
                        <img src="../assets/images-fylo/icon-email.svg" alt="" class="w-5" />
                        <p class="text-sm">example@fylo.com</p>
                    </div>
                </div>

                <div class="flex flex-col space-y-4">
                    <a href="#" class="hover:text-accent-cyan">About Us</a>
                    <a href="#" class="hover:text-accent-cyan">Jobs</a>
                    <a href="#" class="hover:text-accent-cyan">Press</a>
                    <a href="#" class="hover:text-accent-cyan">Blog</a>
                </div>

                <div class="flex flex-col space-y-4">
                    <a href="#" class="hover:text-accent-cyan">Contact Us</a>
                    <a href="#" class="hover:text-accent-cyan">Terms</a>
                    <a href="#" class="hover:text-accent-cyan">Privacy</a>
                </div>

                <div class="flex justify-center md:justify-end items-center h-fit gap-4">

                    <a href="#"
                        class="w-10 h-10 bg-[#151c2b] rounded-full flex items-center justify-center hover:text-cyan-400 transition-all group">
                        <img src="../assets/images-fylo/facebook.svg" class="w-6 h-6" alt="facebook" />
                    </a>

                    <a href="#"
                        class="w-10 h-10 bg-[#151c2b] rounded-full flex items-center justify-center hover:text-cyan-400 transition-all group">
                        <img src="../assets/images-fylo/twitter.svg" class="w-6 h-6" alt="twitter" />
                    </a>

                    <a href="#"
                        class="w-10 h-10 bg-[#151c2b] rounded-full flex items-center justify-center hover:text-cyan-400 transition-all group">
                        <img src="../assets/images-fylo/instagram.svg" class="w-6 h-6" alt="instagram" />
                    </a>
                </div>

            </div>
        </div>
    </footer>
</template>