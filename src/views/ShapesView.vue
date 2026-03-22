<template>
  <el-row :gutter="20" class="h-100">
      <el-col :span="8" class="h-100">
          <div class="random-number">
            <img class="pointer h-100 w-100" :src="`./assets/shapes/${text}.png`" width="100" height="100" />
          </div>
      </el-col>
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
      // const alphabets = [ "ण", "ष", "क्ष", "त्र"];
      const alphabets = ["circle", "ellipse","hexagon", "oval", "pentagon","rectangle","square","star","triangle"];
      // const alphabets = ["ा", "ि", "ी", "ु", "ू", "ृ", "ॅ", "े", "ै", "ो", "ौ"];
      // const alphabets = ["अ", "आ", "इ", "ई", "उ", "ऊ", "ए", "ऐ","ओ", "औ", "अं", "अः", "ॠ"];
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
