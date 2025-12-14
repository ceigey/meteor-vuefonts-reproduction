<script setup>
import Hello from "../components/Hello.vue";
import Info from "../components/Info.vue";
</script>

<template>
    <h1 class="text-3xl font-bold my-6 font-open-sans">Welcome to Meteor!</h1>
    <p class="mb-4 font-bogle">
        Reproducing an issue with
        <a
            href="https://github.com/cssninjaStudio/unplugin-fonts"
            class="underline font-bold font-roboto"
            >Unplugin Fonts</a
        >
    </p>
    <Hello />
    <Info />
</template>

<style>
.font-bogle {
    font-family: "BBH Bogle", monospace;
}

.font-roboto {
    font-family: "Roboto", monospace;
}

.font-open-sans {
    font-family: "Open Sans", monospace;
}
</style>
