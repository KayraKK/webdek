<template>
  <div class="app">
    <header class="header">
      <div class="container">
        <h1 class="logo">🎬 КиноВечер</h1>
        <button class="quiz-btn" @click="showQuiz = true">
          Не знаю что хочу
        </button>
      </div>
    </header>

    <main class="main">
      <div class="container">
        <FilterBar 
          :genres="genres"
          :selectedGenre="selectedGenre"
          @update:genre="selectedGenre = $event"
        />

        <Tabs 
          :activeTab="activeTab"
          @update:tab="activeTab = $event"
          :favoritesCount="favorites.length"
          :watchlistCount="watchlist.length"
          :maybeCount="maybe.length"
        />

        <div class="movies-grid">
          <MovieCard 
            v-for="movie in filteredMovies"
            :key="movie.id"
            :movie="movie"
            :isFavorite="favorites.includes(movie.id)"
            :isWatchlist="watchlist.includes(movie.id)"
            :isMaybe="maybe.includes(movie.id)"
            @toggleFavorite="toggleFavorite(movie.id)"
            @toggleWatchlist="toggleWatchlist(movie.id)"
            @toggleMaybe="toggleMaybe(movie.id)"
          />
        </div>

        <div v-if="filteredMovies.length === 0" class="empty-state">
          <p>Фильмы не найдены 😔</p>
        </div>
      </div>
    </main>

    <QuizModal 
      v-if="showQuiz"
      @close="showQuiz = false"
      @selectMovie="handleQuizResult"
    />
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';
import { movies, genres } from './data/movies';
import FilterBar from './components/FilterBar.vue';
import Tabs from './components/Tabs.vue';
import MovieCard from './components/MovieCard.vue';
import QuizModal from './components/QuizModal.vue';

const selectedGenre = ref('Все');
const activeTab = ref('all');
const showQuiz = ref(false);

const favorites = ref([]);
const watchlist = ref([]);
const maybe = ref([]);

const filteredMovies = computed(() => {
  let result = movies;

  if (activeTab.value === 'favorites') {
    result = result.filter(m => favorites.value.includes(m.id));
  } else if (activeTab.value === 'watchlist') {
    result = result.filter(m => watchlist.value.includes(m.id));
  } else if (activeTab.value === 'maybe') {
    result = result.filter(m => maybe.value.includes(m.id));
  }

  if (selectedGenre.value !== 'Все') {
    result = result.filter(m => m.genre.includes(selectedGenre.value));
  }

  return result;
});

const toggleFavorite = (id) => {
  if (favorites.value.includes(id)) {
    favorites.value = favorites.value.filter(i => i !== id);
  } else {
    favorites.value.push(id);
  }
};

const toggleWatchlist = (id) => {
  if (watchlist.value.includes(id)) {
    watchlist.value = watchlist.value.filter(i => i !== id);
  } else {
    watchlist.value.push(id);
  }
};

const toggleMaybe = (id) => {
  if (maybe.value.includes(id)) {
    maybe.value = maybe.value.filter(i => i !== id);
  } else {
    maybe.value.push(id);
  }
};

const handleQuizResult = (movie) => {
  showQuiz.value = false;
  alert(`Рекомендуем: ${movie.title}!`);
};
</script>

<style scoped>
.app {
  min-height: 100vh;
  background: linear-gradient(135deg, #0f0c29 0%, #302b63 50%, #24243e 100%);
  color: #fff;
}

.header {
  background: rgba(0, 0, 0, 0.3);
  backdrop-filter: blur(10px);
  padding: 1.5rem 0;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 2rem;
}

.header .container {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  font-size: 2rem;
  font-weight: bold;
  background: linear-gradient(45deg, #ff6b6b, #feca57);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.quiz-btn {
  background: linear-gradient(45deg, #ff6b6b, #ee5a6f);
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 25px;
  font-size: 1rem;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
  font-weight: 600;
}

.quiz-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(255, 107, 107, 0.4);
}

.main {
  padding: 2rem 0;
}

.movies-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 2rem;
  margin-top: 2rem;
}

.empty-state {
  text-align: center;
  padding: 4rem 2rem;
  font-size: 1.5rem;
  opacity: 0.6;
}

@media (max-width: 768px) {
  .header .container {
    flex-direction: column;
    gap: 1rem;
  }
  
  .movies-grid {
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    gap: 1rem;
  }
}
</style>