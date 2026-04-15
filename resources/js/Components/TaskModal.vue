<script setup>
defineProps({
    show: Boolean,
    title: String,
    description: String
})

defineEmits([
    'close',
    'submit',
    'update:title',
    'update:description'
])
</script>

<template>
    <div
        v-if="show"
        class="fixed inset-0 bg-black bg-opacity-40 flex items-center justify-center z-50"
    >
        <div class="bg-white rounded-2xl shadow-xl w-full max-w-lg p-6">
            <h2 class="text-2xl font-bold mb-4">
                Add New Task
            </h2>

            <input
                :value="title"
                @input="$emit('update:title', $event.target.value)"
                placeholder="Task title"
                class="w-full border rounded-lg px-4 py-3 mb-4"
            />

            <textarea
                :value="description"
                @input="$emit('update:description', $event.target.value)"
                placeholder="Description"
                class="w-full border rounded-lg px-4 py-3 mb-4"
            ></textarea>

            <div class="flex justify-end gap-3">
                <button
                    @click="$emit('close')"
                    class="px-4 py-2 rounded bg-gray-200"
                >
                    Cancel
                </button>

                <button
                    @click="$emit('submit')"
                    class="px-4 py-2 rounded bg-blue-600 text-white"
                >
                    Save Task
                </button>
            </div>
        </div>
    </div>
</template>