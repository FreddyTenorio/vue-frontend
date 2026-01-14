<script setup>

</script>

<template>
    <div>
        <h1>Bienvenido</h1>
        <div>
            <div>
                <h3>Total Productos</h3>
                <p>{{ store.products.legth }}</p>
            </div>
            <div>
                <h3>Stock Bajo (menos de 10)</h3>
                <p>{{ store.products.legth }}</p>
            </div>
        </div>
    </div>
    <div>
        <router-link to="/inventario"></router-link>
        Ir al inventario ->
    </div>
</template>

<style></style>