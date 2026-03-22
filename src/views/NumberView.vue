<template>
    <el-row :gutter="20" class="h-100">
        <el-col :span="8" class="h-100"
            ><div class="grid-content bg-purple h-100"
        /></el-col>
        <el-col :span="8" class="h-100">
            <div class="random-number">{{ text }}</div>
        </el-col>
        <el-col :span="8" class="h-100"
            ><div class="grid-content bg-purple h-100"
        /></el-col>
    </el-row>
</template>

<script>
import { ref } from 'vue';

export default {
    setup() {
        const text = ref('');
        const arrPointer = ref(0);
        // expose to template and other options API hooks
        return {
            text,
            arrPointer
        };
    },

    mounted() {
        const alphabets = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
        let shuffledAlphabets = this.shuffleAlphabets(alphabets);
        setInterval(() => {
            if(this.arrPointer == shuffledAlphabets.length){
                this.arrPointer = 0;
                shuffledAlphabets = this.shuffleAlphabets(alphabets);
            }
            this.text = shuffledAlphabets[this.arrPointer];
            // this.text = shuffledAlphabets[this.arrPointer]+alphabets2[this.arrPointer%alphabets2.length];
            // console.log({ shuffledAlphabets }, this.text, this.arrPointer);
            this.arrPointer = this.arrPointer + 1;
        }, 2000);
    },
    methods:{
        shuffleAlphabets: function (alphabets) {
            return alphabets.map(v=>({v, sort:Math.random()})).sort((a,b)=>a.sort-b.sort).map(({v})=>v)    
        }
    }
};
</script>
<style scoped>
.random-number {
    text-align: center;
    font-size: 300px;
    --un-bg-opacity: 1;
    color: rgba(192, 132, 252, var(--un-bg-opacity));
    height: 100%;
    display: flex;
    justify-content: center;
    align-items: center;
}
</style>
