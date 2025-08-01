<script setup>
import Grid from '../Grid.vue'
import { gymHealthFacts } from '../../utils'

const props = defineProps({
    handleSelectWorkout: Function,
    firstIncompleteWorkoutIndex: Number
})

const randomNumber = Math.floor(Math.random() * gymHealthFacts.length)
const todaysFact = gymHealthFacts[randomNumber]
</script>

<template>
    <section id="dashboard">
        <div class="card tip-container">
            <h2 class="text-gradient">Welcome Smoldier</h2>
            <div>
                <p class="tip"><strong>Daily Tip</strong><br />{{ todaysFact }}</p>
            </div>
            <button @click="() =>
                handleSelectWorkout(firstIncompleteWorkoutIndex < 0 ? 0 : firstIncompleteWorkoutIndex)">Start Workout
                &rarr;</button>
        </div>
        <Grid v-bind="props" />
    </section>
</template>

<style scoped>
#dashboard {
    display: flex;
    flex-direction: column;
    gap: 1rem;
    padding: 2rem 1rem;
    background: #f8f9fa;
    min-height: 100vh;
}

.tip-container {
    display: flex;
    flex-direction: column;
    gap: 1rem;
    align-items: center;
    background: #fff;
    border-radius: 12px;
    box-shadow: 0 4px 24px rgba(0, 0, 0, 0.08);
    padding: 2rem;
    max-width: 500px;
    width: 100%;
}

.tip {
    font-size: 1.1rem;
    color: #333;
    background: #f0f4f8;
    border-radius: 8px;
    padding: 0.75rem 1rem;
    margin: 0;
}

.text-gradient {
    background: linear-gradient(90deg, #007cf0, #00dfd8);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    font-weight: 700;
    font-size: 2rem;
    margin-bottom: 0.5rem;
}

button {
    background: linear-gradient(90deg, #007cf0, #00dfd8);
    color: #fff;
    border: none;
    border-radius: 8px;
    padding: 0.75rem 1.5rem;
    font-size: 1rem;
    font-weight: 600;
    cursor: pointer;
    transition: background 0.2s;
}

button:hover {
    background: linear-gradient(90deg, #005fa3, #00bfae);
}

@media (min-width: 640px) {
    #dashboard {
        padding: 3rem 2rem;
    }

    .card.tip-container {
        gap: 1.5rem;
        padding: 2.5rem;
    }
}
</style>