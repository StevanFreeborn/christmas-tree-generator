<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref, useTemplateRef, watch } from "vue";

const mode = ref<"ornaments" | "lights">("ornaments");
const sizeOfTree = ref(3);

const treeRows = computed(() => {
  const rows = [];

  for (let i = 0; i < sizeOfTree.value; i++) {
    const cells = [];
    const numberOfCells = i * 2 + 1;

    for (let j = 0; j < numberOfCells; j++) {
      cells.push({});
    }

    rows.push(cells);
  }

  return rows;
});

watch(sizeOfTree, () => {
  ornaments.value = [];
});

const treeRef = useTemplateRef("tree");
const ornaments = ref<Array<{ x: number; y: number, color: string }>>([]);
const lights = ref<Array<{ x: number; y: number }>>([]);

function handleOrnamentClick(i: number) {
  ornaments.value.splice(i, 1);
}

function handleLightClick(i: number) {
  lights.value.splice(i, 1);
}

function handleClearAllClick() {
  ornaments.value = [];
  lights.value = [];
}

function handleClick(event: MouseEvent) {
  const target = event.target as HTMLElement;
  const isCell = target.classList.contains("cell");

  if (isCell === false) return;
  
  const rect = treeRef.value!.getBoundingClientRect();
  
  if (mode.value === "lights") {
    const location = {
      x: event.clientX - rect.left,
      y: event.clientY - rect.top,
    };

    lights.value.push(location);

    return;
  }

  const location = {
    x: event.clientX - rect.left,
    y: event.clientY - rect.top,
    color: `hsl(${(ornaments.value.length * 137.5) % 360}, 100%, 50%)`,
  };

  ornaments.value.push(location);
}

onMounted(() => {
  document.addEventListener("click", handleClick);
});

onUnmounted(() => {
  document.removeEventListener("click", handleClick);
});
</script>

<template>
  <main>
    <h1>Merry Christmas!</h1>
    <div class="controls">
      <div class="control-group">
        <label for="size">Size of tree:</label>
        <input
          id="size"
          type="range"
          v-model.number="sizeOfTree"
          min="3"
          max="10"
        />
      </div>
      <div class="control-group">
        <label for="mode">Mode:</label>
        <select id="mode" v-model="mode">
          <option value="ornaments">Ornaments</option>
          <option value="lights">Lights</option>
        </select>
      </div>
      <div class="control-group">
        <button @click="handleClearAllClick">Clear All</button>
      </div>    
    </div>
    <div class="tree" ref="tree">
      <div>
        <div
          v-for="(row, rowIndex) in treeRows"
          :key="`row-${rowIndex}`"
          class="row"
        >
          <div
            v-for="(_, cellIndex) in row"
            :key="`cell-${rowIndex}-${cellIndex}`"
            class="cell"
          ></div>
        </div>
      </div>
      <div
        v-for="(ornament, index) in ornaments"
        :key="`ornament-${index}`"
        class="ornament"
        :style="{
          top: `${ornament.y - 10}px`,
          left: `${ornament.x - 10}px`,
          background: ornament.color,
        }"
        @click.stop="handleOrnamentClick(index)"
      ></div>
      <div
        v-for="(light, index) in lights"
        :key="`light-${index}`"
        class="light"
        :style="{
          top: `${light.y - 5}px`,
          left: `${light.x - 5}px`,
        }"
        @click.stop="handleLightClick(index)"
      ></div>
      <div class="trunk"></div>
    </div>
  </main>
</template>

<style scoped>
main {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
}

main h1 {
  color: #ffffff;
}

.controls {
  display: flex;
  gap: 1rem;
}

.control-group {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
}

.control-group label {
  color: #ffffff;
  font-weight: bold;
}

.tree {
  --cell-size: 50px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0;
  position: relative;
}

.ornament {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  position: absolute;
}

.light {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  position: absolute;
  background: yellow;
  box-shadow: 0 0 10px 2px yellow;
  animation: blink 5s infinite;
}

@keyframes blink {
  0%, 100% {
    opacity: 1;
  }
  50% {
    opacity: 0.2;
  }
}

.trunk {
  width: var(--cell-size);
  height: var(--cell-size);
  background: #4a2109;
}

.row {
  display: flex;
  justify-content: center;
}

.cell {
  width: var(--cell-size);
  height: var(--cell-size);
  background: #355829;
  box-shadow: 0 0 10px 2px rgba(0, 0, 0, 0.5);
}
</style>
