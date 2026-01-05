<template>
    <div>
        <div v-if="has_error">Error!!!!</div>
        <div v-else>
            <div class="grid grid-cols-1 md:grid-cols-4 gap-6">
                <UPageCard v-for="item in depts">
                    <template #title>
                        <h1 class="text-blue-500">{{ item.department }}</h1>
                    </template>
                    <template #description>
                        <h2>{{ item.phone }}</h2>
                        <h2>{{ item.email }}</h2>
                    </template>
                </UPageCard>
            </div>
        </div>
    </div>
</template>




<script setup>


    let depts = ref(null)
    let has_error = ref(false)
    await 
        $fetch("http://localhost:3001/api/department/")
        .then(result => {
            depts.value = result.data
        })
        .catch(error => {
            has_error.value = true
        })


</script>
