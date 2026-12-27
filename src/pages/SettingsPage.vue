<script setup lang="ts"> 

import QRComponent from '../components/QRComponent.vue';
import { useSettingsStore } from '../stores/settingsStore.ts';
import { onMounted, ref, inject } from 'vue';
import { useTimetableItemStore } from '../stores/timetableItemStore';

const settingsStore = useSettingsStore();
const timetableStore = useTimetableItemStore();

const theme: Theme = inject('selectedtheme');

const toggleRedTheme = () => {
    settingsStore.settings.redMode = !settingsStore.settings.redMode;
    // console.log(settingsStore.settings.redMode);
    console.log(JSON.parse(localStorage.getItem("settings")!));
    settingsStore.saveSettings();
};

const exportTimetable = () => {
    if(localStorage.getItem("items") !== null) {
        const data = localStorage.getItem("items");
        let element = document.createElement('a');
        element.setAttribute('href', 'data:application/json;charset=utf-8,' + encodeURIComponent(data));
        element.setAttribute('download', 'fftimetabler-export.json');

        element.style.display = 'none';
        document.body.appendChild(element);

        element.click();
        document.body.removeChild(element);    
    }
}

const timetableImport = (event: Event) => {
    const input = event.target as HTMLInputEvent;
    const file = input.files[0];

    file.text().then((data) => {
        console.log(data);
        localStorage.setItem("items", data);
    });

    timetableStore.loadFromLocalStorage();
};

</script>

<template>
    <div class="ios-scroll pb-[150px]">
        <div class="">
            <QRComponent />
            <div class="m-3">
                <input type="checkbox" @change="toggleRedTheme" :checked="settingsStore.settings.redMode" id="redtheme"/>
                <label for="checkbox" class="pl-2">Red Theme</label>
            </div>
        </div>
        <button @click="exportTimetable" class="border-1 p-2 block m-2 w-[95%]" :style="{ backgroundColor: theme.buttoncolour }">Export Timetable</button>
        <label for="file-input" class="border-1 p-2 block m-2 w-[95%] text-center" :style="{ backgroundColor: theme.buttoncolour }">
            Import Timetable
        </label>
        <input id="file-input" class="sr-only" type="file" hidden @change="timetableImport" />
    </div>
</template>

<style scoped></style>