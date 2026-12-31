<script setup lang="ts"> 

import QRComponent from '../components/QRComponent.vue';
import { useSettingsStore } from '../stores/settingsStore.ts';
import { ref, inject } from 'vue';
import { useTimetableItemStore } from '../stores/timetableItemStore';
import getPWADisplayMode from '../util/PWAHelper';

const settingsStore = useSettingsStore();
const timetableStore = useTimetableItemStore();

const theme: Theme = inject('selectedtheme');

const toggleRedTheme = () => {
    settingsStore.settings.redMode = !settingsStore.settings.redMode;
    // console.log(settingsStore.settings.redMode);
    console.log(JSON.parse(localStorage.getItem("settings")!));
    settingsStore.saveSettings();
};

const exportTimetable = async () => {
    console.log(getPWADisplayMode());
    console.log(`Navigator can share: ${navigator.canShare()}`);

    // if the PWA is installed I want to use the navigator share functionality
    // there was an issue with timetable exports not working in the iOS PWA

    if(localStorage.getItem("items") === null) {
        return;
    }

    const data = localStorage.getItem("items");
    const file = new File([data], "fftimetabler-export.txt", {
        type: "text/plain",
    });
    
    if ((navigator.canShare && navigator.canShare({files: [file]})) && getPWADisplayMode() === 'standalone') {
        try {
            await navigator.share({files: [file]});
            console.log('Shared successfully');
        } catch (error) {
            if (error.name !== 'AbortError') {
                console.error('Share failed:', error);
            }
        }
    }
    else {
        console.log("falling back to regular download");
        downloadFile(data.value);
    }
}

const downloadFile = async (data) => { 
    let element = document.createElement('a');
    element.setAttribute('href', 'data:application/json;charset=utf-8,' + encodeURIComponent(data));
    element.setAttribute('download', 'fftimetabler-export.json');

    element.style.display = 'none';
    document.body.appendChild(element);

    element.click();
    document.body.removeChild(element);    
};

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
        <button type="button" @click="exportTimetable" class="border-1 p-2 block m-2 w-[95%]" :style="{ backgroundColor: theme.buttoncolour }">Export Timetable</button>
        <label for="file-input" class="border-1 p-2 block m-2 w-[95%] text-center self-center" :style="{ backgroundColor: theme.buttoncolour }">
            Import Timetable
        </label>
        <input id="file-input" class="sr-only" type="file" hidden @change="timetableImport" />
    </div>
</template>

<style scoped></style>