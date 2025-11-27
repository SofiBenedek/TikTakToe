<template>
    <h1>Tic Tac Toe</h1>
    <p v-if="!table.length" class="btn btn-primary" @click="start()"> Kezdés</p>
    
    <p v-else>Játékos: {{ player }}</p>
    <div class="row" v-for="(row, rowIndex) in table" >
        <div class="col-1" v-for="(col, colIndex) in row">
            <!-- {{ col }} -->
            <div class="cell"> {{ table[rowIndex][ colIndex] }} </div>
        </div>
    </div>
</template>

<script setup>
    import { ref } from 'vue';
    const table = ref([])
    const gameOver = ref(false)
    const player = ref('X')
    const start = () =>{
        for (let i = 0; i < 3; i++){
            table.value.push([null, null, null])
        }
        console.table(table.value)
    }
</script>

<style scoped>
    .cell{
        width: 6em;
        height: 6em;
        padding: 2em;
        border: 1px solid;
    }
    .cell:hover{
        background-color: aquamarine;
    }
</style>