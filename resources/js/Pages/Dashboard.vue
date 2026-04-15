<script setup>
import TaskModal from '@/Components/TaskModal.vue'
import Header from '@/Components/Header.vue'
import Footer from '@/Components/Footer.vue'
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue'
import { Head } from '@inertiajs/vue3'
import { ref, onMounted, computed } from 'vue'
import axios from 'axios'

const tasks = ref([])
const title = ref('')
const description = ref('')
const filter = ref('all')
const showModal = ref(false)

const loadTasks = async () => {
    const response = await axios.get('/tasks')
    tasks.value = response.data
}

const addTask = async () => {
    if (!title.value.trim()) return

    await axios.post('/tasks', {
        title: title.value,
        description: description.value
    })

    title.value = ''
    description.value = ''
    showModal.value = false
    loadTasks()
}

const deleteTask = async (id) => {
    await axios.delete('/tasks/' + id)
    loadTasks()
}

const toggleTask = async (task) => {
    await axios.put('/tasks/' + task.id, {
        title: task.title,
        description: task.description,
        completed: !task.completed
    })

    loadTasks()
}

const filteredTasks = computed(() => {
    if (filter.value === 'done') {
        return tasks.value.filter(task => task.completed)
    }

    if (filter.value === 'pending') {
        return tasks.value.filter(task => !task.completed)
    }

    return tasks.value
})

onMounted(() => {
    loadTasks()
})
</script>

<template>
    <Head title="To Do List" />

    <AuthenticatedLayout>
        <Header />
        <template #header>
            <div class="flex justify-between items-center">
                <h2 class="text-2xl font-bold text-gray-800">
                    My Tasks
                </h2>
                <span class="text-sm text-gray-500">
                    {{ tasks.length }} Tasks
                </span>
            </div>
        </template>

        <div class="py-10 px-4">
            <div class="max-w-4xl mx-auto bg-white rounded-2xl shadow-lg p-8">

                <h1 class="text-3xl font-bold mb-2 text-gray-800">
                    Productivity Dashboard
                </h1>

                <p class="text-gray-500 mb-8">
                    Stay organized and manage your daily tasks efficiently.
                </p>

                <button
                    @click="showModal = true"
                    class="bg-blue-600 hover:bg-blue-700 text-white px-6 py-3 rounded-lg mb-8"
                >
                    + New Task
                </button>

                <TaskModal
                    :show="showModal"
                    :title="title"
                    :description="description"
                    @close="showModal = false"
                    @submit="addTask"
                    @update:title="title = $event"
                    @update:description="description = $event"
                />

                <div class="flex gap-2 mb-6">
                    <button @click="filter='all'" class="px-4 py-2 rounded bg-gray-200">
                        All
                    </button>

                    <button @click="filter='pending'" class="px-4 py-2 rounded bg-yellow-200">
                        Pending
                    </button>

                    <button @click="filter='done'" class="px-4 py-2 rounded bg-green-200">
                        Completed
                    </button>
                </div>

                <div v-if="filteredTasks.length === 0" class="text-center text-gray-400 py-10">
                    No tasks found.
                </div>

                <div
                    v-for="task in filteredTasks"
                    :key="task.id"
                    class="border border-gray-200 rounded-xl p-5 mb-4 flex justify-between items-start shadow-sm"
                >
                    <div>
                        <h3
                            class="text-lg font-semibold"
                            :class="task.completed ? 'line-through text-gray-400' : 'text-gray-800'"
                        >
                            {{ task.title }}
                        </h3>

                        <p class="text-sm text-gray-500 mt-1">
                            {{ task.description }}
                        </p>
                    </div>

                    <div class="flex gap-2">
                        <button
                            @click="toggleTask(task)"
                            class="bg-green-500 hover:bg-green-600 text-white px-4 py-2 rounded-lg"
                        >
                            Done
                        </button>

                        <button
                            @click="deleteTask(task.id)"
                            class="bg-red-500 hover:bg-red-600 text-white px-4 py-2 rounded-lg"
                        >
                            Delete
                        </button>
                    </div>
                </div>

            </div>
        </div>

        <Footer />
    </AuthenticatedLayout>
</template>