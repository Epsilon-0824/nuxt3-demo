<script setup lang="ts">
    const route = useRoute()
</script>

<template>
    <div>
        <h1>User Page</h1>
        <p>User: {{ $route.params.id }}</p>
        <p>Type: {{ $route.query.type }}</p>
        <p>Page: {{ $route.query.page }}</p>
    </div>
</template>

<style scoped>

</style>