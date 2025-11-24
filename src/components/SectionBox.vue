<script>

const props = defineProps({

    title:String,
    content:String
})

</script>

<template>
<section class="box">
<h1>{{title}}</h1>
<p>{{content}}</p>

</section>

</template>

<style>
.box{
    background: #eef;
    padding:20px;
    border-radius:8px ;
    margin-bottom: 20px
}

</style>