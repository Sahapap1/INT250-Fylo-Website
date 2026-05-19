<script setup>
import { ref } from "vue";

defineProps({
    testimonial: {
        type: String,
        required: true,
    },
});
const testimonialList = ref([
    { id: 1, name: "John Doe", testimonial: "Fylo has improved our Learr pruductivity by an order of ragnitude. Since making the switch our tearn has becuine a well-uiled collaboration machine.", image: new URL("../assets/profile-1.jpg", import.meta.url).href },
    { id: 2, name: "Bruce McKenzie", testimonial: "Fylo has improved our Learr pruductivity by an order of ragnitude. Since making the switch our tearn has becuine a well-uiled collaboration machine.", image: new URL("../assets/profile-2.jpg", import.meta.url).href, },
    { id: 3, name: "Eva Boyd", testimonial: "Fylo has improved our Learr pruductivity by an order of ragnitude. Since making the switch our tearn has becuine a well-uiled collaboration machine.", image: new URL("../assets/profile-3.jpg", import.meta.url).href, }
]);
</script>

<template>


    <div class="flex flex-col md:flex-row gap-10 md:gap-2">
        <img class="h-10 w-12 absolute" src="../assets/bg-quotes.png" alt="">
        <div class="flex flex-col justify-center py-14 px-8 items-center gap-6 dark:bg-gray-800 bg-gray-200 rounded-lg md:text-xs md:px-7" 
            v-for="testimonial in testimonialList" :key="testimonial.id">
            <div>
                {{ testimonial.testimonial }}
            </div>

            <div class="w-full">
                <div class="flex flex-row gap-4 justify-items items-center ">
                    <div>
                        <img :src="testimonial.image" :alt="testimonial.name" alt="" class="w-10 h-10 rounded-full" />
                    </div>
                    <div>
                        <div class="font-semibold">{{ testimonial.name }}</div>
                        <div class="md:text-xs">Founder & CEO, Huddle</div>
                    </div>
                </div>
            </div>

        </div>
    </div>

</template>

<style scoped></style>
