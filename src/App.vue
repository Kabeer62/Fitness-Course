<script setup>
import Welcome from './components/pages/Welcome.vue';
import Layout from './components/layouts/Layout.vue';
import Dashborad from './components/pages/Dashboard.vue';
import Workout from './components/pages/Workout.vue';

import { computed, ref, onMounted } from 'vue'
import { workoutProgram } from './utils';

// a big reactive object tracking every workout's input values
const defaultData = {}
for (let workoutIdx in workoutProgram) {
    const workoutData = workoutProgram[workoutIdx]
    //create a for loop where we iterate over every workout
    defaultData[workoutIdx] = {} // initialize the workout data obj

    // nested loop to loop over every exercise within a workout, 
    // and initialize it's input value to an empty string
    for (let e of workoutData.workout) {
        defaultData[workoutIdx][e.name] = ''
    }
}

// a ref that says "which screen are we on?" (1, 2 or 3)
const selectedDisplay = ref(1);
const data = ref(defaultData) //{1.....30: {execise_name: '', .....}}
const selectedWorkout = ref(-1) // which day user picked

// computed helpers based on data
const isWorkoutComplete = computed(() => {
    const currWorkout = data.value?.[selectedWorkout.value]
    if (!currWorkout) { return false } //guard close to exit function

    const isCompleteCheck = Object.values(currWorkout).every(ex => !!ex)
    console.log('ISCOMPLETE: ', isCompleteCheck)
    return isCompleteCheck
})

const firstIncompleteWorkoutIndex = computed(() => {
    const allWorkouts = data.value
    if (!allWorkouts) {
        return -1
    }

    // loop over every key value pair, and check if the workout is complete or not
    for (const [index, workout] of Object.entries(allWorkouts)) {
        const isComplete = Object.values(workout).every(ex => !!ex)
        if (!isComplete) {
            return parseInt(index)
        }
    }
    return -1 //all are complete
})

function handleChangeDisplay(idx) {
    selectedDisplay.value = idx
}

function handleSelectWorkout(idx) {
    selectedDisplay.value = 3
    selectedWorkout.value = idx
}

function handleSaveWorkout() {
    //save the current data snapshot to localstorage so that we can retrive it next time
    localStorage.setItem('workout', JSON.stringify(data.value))
    //show the Dashboard
    selectedDisplay.value = 2

    // deselect a workout
    selectedWorkout.value = -1
}

function handleResetPlan() {
    selectedDisplay.value = 2
    selectedWorkout.value = -1
    data.value = defaultData
    localStorage.removeItem('workout')
}

onMounted(() => {
    if (!localStorage) {return}
    if (localStorage.getItem('workout')) {
        //only enter the if block if we find some data saved to the key workouts in locakstorage database
        const savedData = JSON.parse(localStorage.getItem('workout'))
        data.value = savedData
        selectedDisplay.value = 2 //if they have data then we don't want them to landing on the welcome screen every time
    }
})
</script>

<template>
    <layout>
        <!-- Page 1 -->
        <welcome :handleChangeDisplay="handleChangeDisplay" v-if="selectedDisplay == 1" />
        <!-- Page 2 -->
        <Dashborad :handleResetPlan="handleResetPlan" :firstIncompleteWorkoutIndex="firstIncompleteWorkoutIndex" :handleSelectWorkout="handleSelectWorkout"
            v-if="selectedDisplay == 2" />
        <!-- Page 3 -->
        <workout :handleSaveWorkout="handleSaveWorkout" :isWorkoutComplete="isWorkoutComplete" :data="data"
            :selectedWorkout="selectedWorkout" v-if="workoutProgram?.[selectedWorkout]" />
    </layout>
</template>

<style scoped></style>