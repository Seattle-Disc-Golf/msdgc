<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue';

const props = defineProps({
  modelValue: { type: String, default: '' },
  placeholder: { type: String, default: '📅' },
});
const emit = defineEmits(['update:modelValue']);

const GROUPS = [
  { name: 'Disc golf', emoji: ['🥏', '🏆', '🥇', '🥈', '🥉', '🎯', '⛳', '🏷️', '🎽', '🧢', '👟', '📣'] },
  { name: 'Events', emoji: ['📅', '🗓️', '⏰', '🎉', '🎊', '🎈', '🎁', '🎂', '🍕', '🍻', '🌭', '🔥'] },
  { name: 'Work & course', emoji: ['🛠', '🔧', '🪚', '🧹', '🌲', '🌳', '🍂', '🍁', '🌱', '🚧', '🧤', '♻️'] },
  { name: 'Seasons & weather', emoji: ['☀️', '🌤️', '🌧️', '❄️', '🌸', '🌻', '🎃', '🦃', '🎄', '🌙', '⭐', '🌈'] },
  { name: 'Money & info', emoji: ['💵', '💰', '🎟️', '📝', '📢', '❗', '❓', '✅', '🆕', '🗳️', '🤝', '❤️'] },
];

const open = ref(false);
const custom = ref('');
const root = ref(null);

const display = computed(() => props.modelValue || props.placeholder);

function pick(e) {
  emit('update:modelValue', e);
  open.value = false;
}

function applyCustom() {
  const v = custom.value.trim();
  if (v) pick(v);
}

function clear() {
  emit('update:modelValue', '');
  open.value = false;
}

function onDocClick(ev) {
  if (open.value && root.value && !root.value.contains(ev.target)) open.value = false;
}
function onKey(ev) {
  if (ev.key === 'Escape') open.value = false;
}

onMounted(() => {
  document.addEventListener('mousedown', onDocClick);
  document.addEventListener('keydown', onKey);
});
onBeforeUnmount(() => {
  document.removeEventListener('mousedown', onDocClick);
  document.removeEventListener('keydown', onKey);
});
</script>

<template>
  <div ref="root" class="relative">
    <button type="button" @click="open = !open"
      class="w-full border border-gray-300 rounded-lg px-3 py-2 flex items-center justify-between bg-white hover:bg-gray-50 focus:outline-none focus:ring-2 focus:ring-blue-500"
      :aria-expanded="open">
      <span class="text-2xl leading-none" :class="{ 'opacity-40': !modelValue }">{{ display }}</span>
      <span class="text-gray-400 text-sm">{{ open ? '▲' : '▼' }}</span>
    </button>

    <div v-if="open"
      class="absolute z-20 mt-1 w-72 sm:w-80 bg-white border border-gray-200 rounded-xl shadow-lg p-3 max-h-80 overflow-y-auto">
      <div v-for="g in GROUPS" :key="g.name" class="mb-2">
        <div class="text-[11px] uppercase tracking-wide text-gray-400 font-semibold mb-1">{{ g.name }}</div>
        <div class="grid grid-cols-6 gap-1">
          <button v-for="e in g.emoji" :key="e" type="button" @click="pick(e)"
            :class="['text-2xl leading-none rounded-md h-10 flex items-center justify-center hover:bg-blue-50',
                     e === modelValue ? 'bg-blue-100 ring-2 ring-blue-400' : '']"
            :title="e">{{ e }}</button>
        </div>
      </div>

      <div class="border-t border-gray-100 pt-2 mt-1">
        <div class="text-[11px] uppercase tracking-wide text-gray-400 font-semibold mb-1">Something else</div>
        <form @submit.prevent="applyCustom" class="flex gap-2">
          <input v-model="custom" type="text" placeholder="Paste an emoji or type text"
            class="flex-1 border border-gray-300 rounded-md px-2 py-1 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500" />
          <button type="submit"
            class="bg-blue-600 hover:bg-blue-700 text-white text-sm px-3 py-1 rounded-md font-medium">Use</button>
        </form>
        <button type="button" @click="clear" class="text-xs text-gray-400 hover:text-red-500 mt-2">Clear symbol</button>
      </div>
    </div>
  </div>
</template>
