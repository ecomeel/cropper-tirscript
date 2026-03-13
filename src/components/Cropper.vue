<script setup lang="ts">
import { ref, computed } from 'vue';

type ImgUrl = string | null;
type Coords = Record<"x" | "y", number>
type CroppCoords = Record<"start" | "end", Coords>

const imgUrl = ref<ImgUrl>(null);
const croppCoords = ref<CroppCoords>({
  start: {x: 0, y: 0},
  end: {x: 0, y: 0},
})

const isSelectArea = ref(false);

// Img render
const orientationImg = ref<"horizont" | "vert">("horizont")
const onloadImg = (e: Event) => {
  const img = e.target as HTMLImageElement;

  orientationImg.value = img.naturalHeight > img.naturalWidth ?
    'vert' :
    'horizont'
}

// Upload File
const onLoadFile = (e: ProgressEvent<FileReader>) => {
  imgUrl.value = e.target?.result as string
}

const onErrorLoadFile = () => {
  console.log('Ошибка загрузки файла')
}

const handleUploadFile = (e: Event) => {
  const target = e.target as HTMLInputElement;
  isSelectArea.value = false;

  if (target.files?.length) {
    const file = target.files[0]
    
    if (file) {
      const reader = new FileReader();

      reader.onload = onLoadFile;
      reader.onerror = onErrorLoadFile;
      reader.readAsDataURL(file);
    }
  }
}


// Cropping
const isDragging = ref(false);

const getClientRect = (e: MouseEvent) => {
  const currentTarget = e.currentTarget as HTMLDivElement;
  return currentTarget.getBoundingClientRect();
}

const startDrag = (e: MouseEvent) => {
  isDragging.value = true;
  isSelectArea.value = true
  const rect = getClientRect(e);

  croppCoords.value.start = {
    x: e.clientX - rect.left,
    y: e.clientY - rect.top,
  }
}

const moveDrag = (e: MouseEvent) => {
  if (!isDragging.value) {
    return
  }

  const rect = getClientRect(e);
  croppCoords.value.end = {
    x: e.clientX - rect.left,
    y: e.clientY - rect.top,
  }
}

const endDrag = () => {
  isDragging.value = false;
  console.log(croppCoords.value.start)
  console.log(croppCoords.value.end)
}

// preview render data
const previewRect = computed(() => ({
  left: Math.min(croppCoords.value.start.x, croppCoords.value.end.x) + 'px',
  top: Math.min(croppCoords.value.start.y, croppCoords.value.end.y) + 'px',
  width: Math.abs(croppCoords.value.start.x - croppCoords.value.end.x) + 'px',
  height: Math.abs(croppCoords.value.start.y - croppCoords.value.end.y) + 'px',
}))

</script>

<template>
<div class="">
  <h1>Cropper</h1>

  <input class="upload-field" type="file" @change="handleUploadFile">

  <div 
    v-if="imgUrl" 
    class="cropper"
    @mousedown="startDrag"
    @mousemove="moveDrag"
    @mouseup="endDrag"
  >
    <img 
      :src="imgUrl" 
      alt="Preview" 
      :class="`img_${orientationImg}`"
      draggable="false" 
      @load="onloadImg"
    />

    <div
      :class="[ 'preview', { 'preview__area': isSelectArea } ]"
      :style="previewRect"
    />
  </div>
</div>
</template>

<style lang="css">
.cropper {
  margin: 20px auto 0;
  width: 300px;
  height: 200px;
  position: relative;
  overflow: hidden;
}

.preview {
  position: absolute;
}

.img_horizont {
  width: 100%;
  height: auto;
}

.img_vert {
  height: 100%;
  width: auto;
}

.preview__area {
  box-shadow: 0 0 0 1000px rgba(0, 0, 0, .7);
  border: 1px solid red;
}
</style>