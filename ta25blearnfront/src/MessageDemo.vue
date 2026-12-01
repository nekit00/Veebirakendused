<script setup>
import { ref } from 'vue';
import Message from './Message.vue';

const samples = [
    { type: 'primary', title: 'Primary', text: 'Main brand message.' },
    { type: 'info', title: 'Info', text: 'A new version is available.' },
    { type: 'success', title: 'Success', text: 'Changes have been saved.' },
    { type: 'warning', title: 'Warning', text: 'Your session expires in 5 minutes.' },
    { type: 'danger', title: 'Error', text: 'Could not send the form. Try again.' },
];

const closed = ref([]);
</script>

<template>
    <h1>Message component</h1>

    <h2>Types, title and close button</h2>
    <template v-for="sample in samples" :key="sample.type">
        <Message
            v-if="!closed.includes(sample.type)"
            :type="sample.type"
            :title="sample.title"
            closable
            @close="closed.push(sample.type)"
        >
            {{ sample.text }}
        </Message>
    </template>
    <button v-if="closed.length" class="button is-small" @click="closed = []">Show all again</button>

    <h2>Defaults (no props)</h2>
    <Message>Without title and close button. Type is "info" by default.</Message>
</template>
