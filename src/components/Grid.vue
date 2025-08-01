<script setup>
import { workoutProgram } from '../utils'

const props = defineProps({
    handleSelectWorkout: Function,
    firstIncompleteWorkoutIndex: Number,
    handleResetPlan: Function
})

const workoutTypes = ['Push', 'Pull', 'Legs']
</script>

<template>
    <section id="grid">
        <button :disabled="workoutIdx > 0 && workoutIdx >
            firstIncompleteWorkoutIndex" @click="() => handleSelectWorkout(workoutIdx)" :key="workoutIdx"
            v-for="(workout, workoutIdx) in Object.keys(workoutProgram)" class="card-button plan-card">
            <div>
                <p>Day {{ workoutIdx < 9 ? '0' + (workoutIdx + 1) : workoutIdx + 1 }}</p>
                        <i class="fa-solid fa-dumbbell" v-if="workoutIdx % 3 == 0"></i>
                        <i class="fa-solid fa-weight-hanging" v-if="workoutIdx % 3 == 1"></i>
                        <i class="fa-solid fa-bolt" v-if="workoutIdx % 3 == 2"></i>
            </div>
            <h3>{{ workoutTypes[workoutIdx % 3] }}</h3>
        </button>
        <button :disabled="firstIncompleteWorkoutIndex != -1" @click="handleResetPlan" class="card-button plan-card-reset">
            <p>Reset</p>
            <i class="fa-solid fa-rotate-left"></i>
        </button>
    </section>
</template>

<style scoped>
#grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 1.5rem;
    padding: 1.5rem 0;
}

#grid button {
    width: 100%;
    margin: 0;
    background: #f8f9fa;
    border: none;
    border-radius: 1rem;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.07);
    transition: transform 0.15s, box-shadow 0.15s;
    cursor: pointer;
    padding: 1.2rem 1rem;
}

#grid button:disabled {
    border-radius: none;
    box-shadow: none;
    transition: none;
    cursor: not-allowed;
}

#grid button:hover:not(:disabled) {
    transform: translateY(-4px) scale(1.03);
    box-shadow: 0 6px 16px rgba(0, 0, 0, 0.12);
}

.plan-card{
    display: flex;
    flex-direction: column;
    gap: 0.7rem;
}

.plan-card-reset {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 0.7rem;
    color: #d32f2f;
    grid-column: 1 / -1;
    margin: 0 auto;
}

.plan-card-reset p {
    font-weight: 600;
    font-size: 1.1rem;
    margin: 0;
    color: #d32f2f;
}

.plan-card-reset i {
    font-size: 1.3rem;
    color: #d32f2f;
}

.plan-card div {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 0.7rem;
}

.plan-card div p {
    text-align: left;
    font-weight: 600;
    font-size: 1.1rem;
    color: #333;
    margin: 0;
}

.plan-card h3 {
    margin: 0;
    font-size: 1.15rem;
    font-weight: 500;
    color: #1976d2;
    letter-spacing: 0.5px;
}

.plan-card i {
    font-size: 1.3rem;
    color: #ff9800;
}

@media (min-width: 640px) {
    #grid {
        grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    }

    #grid button:disabled {
        border-radius: none;
        box-shadow: none;
        transition: none;
    }
}
</style>