<template>
  <div class="tabs">
    <button
      :class="['tab', { active: activeTab === 'all' }]"
      @click="$emit('update:tab', 'all')"
    >
     Все фильмы
    </button>
    <button
      :class="['tab', { active: activeTab === 'favorites' }]"
      @click="$emit('update:tab', 'favorites')"
    >
     Избранное <span v-if="favoritesCount" class="badge">{{ favoritesCount }}</span>
    </button>
    <button
      :class="['tab', { active: activeTab === 'watchlist' }]"
      @click="$emit('update:tab', 'watchlist')"
    >
      📝 Хочу посмотреть <span v-if="watchlistCount" class="badge">{{ watchlistCount }}</span>
    </button>
    <button
      :class="['tab', { active: activeTab === 'maybe' }]"
      @click="$emit('update:tab', 'maybe')"
    >
     Что-то еще <span v-if="maybeCount" class="badge">{{ maybeCount }}</span>
    </button>
  </div>
</template>

<script setup>
defineProps({
  activeTab: String,
  favoritesCount: Number,
  watchlistCount: Number,
  maybeCount: Number
});

defineEmits(['update:tab']);
</script>

<style scoped>
.tabs {
  display: flex;
  gap: 1rem;
  border-bottom: 2px solid rgba(255, 255, 255, 0.1);
  padding-bottom: 0;
}

.tab {
  background: transparent;
  color: rgba(255, 255, 255, 0.6);
  border: none;
  padding: 1rem 1.5rem;
  cursor: pointer;
  transition: all 0.3s;
  font-size: 1rem;
  position: relative;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.tab:hover {
  color: white;
}

.tab.active {
  color: white;
  border-bottom: 3px solid #ff6b6b;
  margin-bottom: -2px;
}

.badge {
  background: #ff6b6b;
  color: white;
  border-radius: 10px;
  padding: 0.2rem 0.6rem;
  font-size: 0.8rem;
  font-weight: bold;
}
</style>