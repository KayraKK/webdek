<template>
  <div class="movie-card">
    <div class="poster">
      <img :src="movie.poster" :alt="movie.title" />
      <div class="rating">⭐ {{ movie.rating }}</div>
    </div>
    
    <div class="info">
      <h3 class="title">{{ movie.title }}</h3>
      <div class="meta">
        <span>📅 {{ movie.year }}</span>
        <span>⏱️ {{ movie.duration }}</span>
      </div>
      <p class="description">{{ movie.description }}</p>
      <div class="genres">
        <span v-for="genre in movie.genre" :key="genre" class="genre-tag">
          {{ genre }}
        </span>
      </div>
      
      <div class="actions">
        <button 
          :class="['action-btn', { active: isFavorite }]"
          @click="$emit('toggleFavorite')"
          title="В избранное"
        >❤️</button>
        <button 
          :class="['action-btn', { active: isWatchlist }]"
          @click="$emit('toggleWatchlist')"
          title="Хочу посмотреть"
        >📝</button>
        <button 
          :class="['action-btn', { active: isMaybe }]"
          @click="$emit('toggleMaybe')"
          title="Может быть"
        >🤔</button>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  movie: Object,
  isFavorite: Boolean,
  isWatchlist: Boolean,
  isMaybe: Boolean
});

defineEmits(['toggleFavorite', 'toggleWatchlist', 'toggleMaybe']);
</script>

<style scoped>
.movie-card {
  background: rgba(255, 255, 255, 0.05);
  border-radius: 15px;
  overflow: hidden;
  transition: transform 0.3s, box-shadow 0.3s;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.movie-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
}

.poster {
  position: relative;
  height: 300px;
  overflow: hidden;
}

.poster img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.rating {
  position: absolute;
  top: 10px;
  right: 10px;
  background: rgba(0, 0, 0, 0.8);
  color: #feca57;
  padding: 0.5rem 0.75rem;
  border-radius: 10px;
  font-weight: bold;
  font-size: 1.1rem;
}

.info {
  padding: 1.5rem;
}

.title {
  font-size: 1.3rem;
  margin: 0 0 0.5rem 0;
  color: white;
}

.meta {
  display: flex;
  gap: 1rem;
  color: rgba(255, 255, 255, 0.6);
  font-size: 0.9rem;
  margin-bottom: 1rem;
}

.description {
  color: rgba(255, 255, 255, 0.8);
  font-size: 0.9rem;
  line-height: 1.5;
  margin-bottom: 1rem;
}

.genres {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

.genre-tag {
  background: rgba(102, 126, 234, 0.3);
  color: #a8b5ff;
  padding: 0.3rem 0.75rem;
  border-radius: 15px;
  font-size: 0.8rem;
}

.actions {
  display: flex;
  gap: 0.5rem;
}

.action-btn {
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  padding: 0.5rem 1rem;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.3s;
  font-size: 1.2rem;
}

.action-btn:hover {
  background: rgba(255, 255, 255, 0.2);
  transform: scale(1.1);
}

.action-btn.active {
  background: linear-gradient(45deg, #ff6b6b, #ee5a6f);
  border-color: transparent;
}
</style>