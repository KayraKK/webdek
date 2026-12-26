<template>
  <div class="modal-overlay" @click.self="$emit('close')">
    <div class="modal">
      <button class="close-btn" @click="$emit('close')">×</button>
      
      <div v-if="currentStep < questions.length" class="quiz-content">
        <h2>{{ questions[currentStep].question }}</h2>
        <div class="options">
          <button
            v-for="option in questions[currentStep].options"
            :key="option.value"
            class="option-btn"
            @click="selectOption(option.value)"
          >
            {{ option.label }}
          </button>
        </div>
        <div class="progress">
          <div class="progress-bar" :style="{ width: progressWidth }"></div>
        </div>
      </div>

      <div v-else class="result">
        <h2>🎉 Мы подобрали для тебя фильм!</h2>
        <div v-if="recommendedMovie" class="recommended">
          <h3>{{ recommendedMovie.title }}</h3>
          <p>{{ recommendedMovie.description }}</p>
          <button class="watch-btn" @click="$emit('selectMovie', recommendedMovie)">
            Смотреть!
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';
import { movies } from '../data/movies.js';

const emit = defineEmits(['close', 'selectMovie']);

const questions = [
  {
    question: "Вы будете смотреть один или с кем-то?",
    options: [
      { label: "🧘 Один", value: "alone" },
      { label: "👥 С компанией", value: "company" },
      { label: "❤️ С любимым человеком", value: "romantic" }
    ]
  },
  {
    question: "Хотите глянуть что-то за вечер или растянуть на несколько дней?",
    options: [
      { label: "⚡ За один вечер", value: "one" },
      { label: "📚 На несколько дней", value: "series" }
    ]
  },
  {
    question: "Какое настроение вам ближе?",
    options: [
      { label: "😄 Лёгкое и весёлое", value: "light" },
      { label: "🤔 Заставляет задуматься", value: "deep" },
      { label: "🔥 Напряжённое и динамичное", value: "intense" },
      { label: "🌌 Эпическое и масштабное", value: "epic" }
    ]
  },
  {
    question: "Предпочитаете реальные истории или фантастику?",
    options: [
      { label: "🏙️ Реальные истории", value: "real" },
      { label: "🚀 Фантастика", value: "fantasy" },
      { label: "🎭 Всё равно", value: "any" }
    ]
  }
];

const answers = ref([]);
const currentStep = ref(0);

const progressWidth = computed(() => {
  return `${(currentStep.value / questions.length) * 100}%`;
});

const recommendedMovie = computed(() => {
  if (answers.value.length < questions.length) return null;

  let filtered = [...movies];

  if (answers.value[0] === "romantic") {
    filtered = filtered.filter(m => m.genre.includes("Мелодрама"));
  } else if (answers.value[0] === "company") {
    filtered = filtered.filter(m => 
      m.genre.includes("Комедия") || m.genre.includes("Боевик")
    );
  }

  if (answers.value[2] === "light") {
    filtered = filtered.filter(m => m.mood === "light");
  } else if (answers.value[2] === "deep") {
    filtered = filtered.filter(m => m.mood === "deep");
  } else if (answers.value[2] === "intense") {
    filtered = filtered.filter(m => m.mood === "intense" || m.mood === "dark");
  } else if (answers.value[2] === "epic") {
    filtered = filtered.filter(m => m.mood === "epic");
  }

  if (answers.value[3] === "real") {
    filtered = filtered.filter(m => !m.genre.includes("Фантастика"));
  } else if (answers.value[3] === "fantasy") {
    filtered = filtered.filter(m => m.genre.includes("Фантастика"));
  }

  if (filtered.length === 0) {
    return movies[Math.floor(Math.random() * movies.length)];
  }

  return filtered.sort((a, b) => b.rating - a.rating)[0];
});

const selectOption = (value) => {
  answers.value.push(value);
  currentStep.value++;
};
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  padding: 2rem;
}

.modal {
  background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
  border-radius: 20px;
  padding: 3rem;
  max-width: 600px;
  width: 100%;
  position: relative;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.close-btn {
  position: absolute;
  top: 1rem;
  right: 1rem;
  background: transparent;
  border: none;
  color: white;
  font-size: 2rem;
  cursor: pointer;
  opacity: 0.6;
  transition: opacity 0.3s;
}

.close-btn:hover {
  opacity: 1;
}

.quiz-content h2 {
  font-size: 1.8rem;
  margin-bottom: 2rem;
  text-align: center;
}

.options {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  margin-bottom: 2rem;
}

.option-btn {
  background: rgba(255, 255, 255, 0.1);
  color: white;
  border: 1px solid rgba(255, 255, 255, 0.2);
  padding: 1.25rem;
  border-radius: 15px;
  cursor: pointer;
  transition: all 0.3s;
  font-size: 1.1rem;
  text-align: left;
}

.option-btn:hover {
  background: rgba(255, 255, 255, 0.2);
  transform: translateX(5px);
}

.progress {
  height: 4px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 2px;
  overflow: hidden;
}

.progress-bar {
  height: 100%;
  background: linear-gradient(90deg, #667eea, #764ba2);
  transition: width 0.3s;
}

.result {
  text-align: center;
}

.result h2 {
  font-size: 2rem;
  margin-bottom: 2rem;
}

.recommended {
  background: rgba(255, 255, 255, 0.05);
  padding: 2rem;
  border-radius: 15px;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.recommended h3 {
  font-size: 1.8rem;
  margin-bottom: 1rem;
  color: #feca57;
}

.recommended p {
  font-size: 1.1rem;
  margin-bottom: 2rem;
  opacity: 0.9;
}

.watch-btn {
  background: linear-gradient(45deg, #ff6b6b, #ee5a6f);
  color: white;
  border: none;
  padding: 1rem 2rem;
  border-radius: 25px;
  font-size: 1.1rem;
  cursor: pointer;
  transition: transform 0.2s;
  font-weight: 600;
}

.watch-btn:hover {
  transform: scale(1.05);
}
</style>