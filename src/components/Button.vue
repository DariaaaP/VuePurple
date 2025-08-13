<script setup></script>

<template>
    <button class="button">
        <slot/>
    </button>
</template>

<style scoped>
    .button {
        width: 335px;
        height: 68px;

        background-color: #008BFE;
        border-radius: 100px;
        border: none;

        color: var(--color-primary);
        font-weight: 400;
        font-size: 24px;
        line-height: 36px;
    }
</style>