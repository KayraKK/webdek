<template>
  <div class="filter-bar">
    <button
      v-for="genre in genres"
      :key="genre"
      :class="['filter-btn', { active: selectedGenre === genre }]"
      @click="$emit('update:genre', genre)"
    >
      {{ genre }}
    </button>
  </div>
</template>

<script setup>
defineProps({
  genres: Array,
  selectedGenre: String
});

defineEmits(['update:genre']);
</script>

<style scoped>
.filter-bar {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
  margin-bottom: 2rem;
}

.filter-btn {
  background: rgba(255, 255, 255, 0.1);
  color: white;
  border: 1px solid rgba(255, 255, 255, 0.2);
  padding: 0.5rem 1.25rem;
  border-radius: 20px;
  cursor: pointer;
  transition: all 0.3s;
  font-size: 0.9rem;
}

.filter-btn:hover {
  background: rgba(255, 255, 255, 0.2);
  transform: translateY(-2px);
}

.filter-btn.active {
  background: linear-gradient(45deg, #667eea, #764ba2);
  border-color: transparent;
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);
}
</style>