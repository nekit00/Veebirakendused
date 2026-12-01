<script setup>
const MESSAGE_TYPES = ['primary', 'info', 'success', 'warning', 'danger'];

defineProps({
    // Message color (Bulma notification modifier)
    type: {
        type: String,
        default: 'info',
        validator: (value) => MESSAGE_TYPES.includes(value),
    },
    title: {
        type: String,
        default: '',
    },
    // Show the close (x) button
    closable: {
        type: Boolean,
        default: false,
    },
});

const emit = defineEmits(['close']);
</script>

<template>
    <div class="notification is-light" :class="`is-${type}`" :role="type === 'danger' ? 'alert' : 'status'">
        <button v-if="closable" class="delete" aria-label="Close message" @click="emit('close')"></button>
        <strong v-if="title" class="is-block">{{ title }}</strong>
        <slot></slot>
    </div>
</template>
