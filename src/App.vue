<template>
  <v-app :theme="currentTheme">
    <!-- Navigation Bar -->
    <v-app-bar app color="primary" elevation="4">
      <v-app-bar-nav-icon @click="drawer = !drawer"></v-app-bar-nav-icon>
      
      <v-app-bar-title class="text-h5 font-weight-medium">
        <v-icon icon="mdi-view-dashboard" class="mr-2" />
        Управление проектами
      </v-app-bar-title>
      
      <v-spacer></v-spacer>
      
      <v-btn @click="toggleTheme">
        <v-icon left>{{ themeIcon }}</v-icon>
        {{ themeText }}
      </v-btn>
      
      <v-menu offset-y>
        <template v-slot:activator="{ props }">
          <v-btn icon v-bind="props">
            <v-icon>mdi-account-circle</v-icon>
          </v-btn>
        </template>
        <v-list>
          <v-list-item>
            <v-list-item-title>Глеб Лятохов</v-list-item-title>
            <v-list-item-subtitle>admin@ProManagement.com</v-list-item-subtitle>
          </v-list-item>
          <v-divider></v-divider>
          <v-list-item>
            <v-list-item-title>Профиль</v-list-item-title>
          </v-list-item>
          <v-list-item>
            <v-list-item-title>Настройки</v-list-item-title>
          </v-list-item>
          <v-list-item>
            <v-list-item-title>Выйти</v-list-item-title>
          </v-list-item>
        </v-list>
      </v-menu>
    </v-app-bar>

    <!-- Navigation Drawer -->
    <v-navigation-drawer v-model="drawer" app temporary>
      <v-list>
        <v-list-item prepend-icon="mdi-view-dashboard" title="Дашборд" value="dashboard"></v-list-item>
        <v-list-item prepend-icon="mdi-format-list-checkbox" title="Задачи" value="tasks"></v-list-item>
        <v-list-item prepend-icon="mdi-chart-line" title="Аналитика" value="analytics"></v-list-item>
        <v-list-item prepend-icon="mdi-account-group" title="Команда" value="team"></v-list-item>
        <v-list-item prepend-icon="mdi-cog" title="Настройки" value="settings"></v-list-item>
      </v-list>
      
      <template v-slot:append>
        <div class="pa-2">
          <v-btn block color="primary" variant="tonal" prepend-icon="mdi-plus">
            Новый проект
          </v-btn>
        </div>
      </template>
    </v-navigation-drawer>

    <!-- Main Content -->
    <v-main>
      <v-container fluid class="pa-6">
        <!-- Welcome Section -->
        <v-row class="mb-6">
          <v-col cols="12">
            <v-card class="gradient-card" elevation="2">
              <v-card-text class="pa-6">
                <div class="d-flex align-center justify-space-between">
                  <div>
                    <div class="text-h4 font-weight-bold mb-2">
                      Добро пожаловать, Глеб! 👋
                    </div>
                    <div class="text-subtitle-1 text-grey-lighten-1">
                      Вот сводка ваших проектов и задач на сегодня
                    </div>
                  </div>
                  <v-chip color="secondary" size="large" variant="flat">
                    <v-icon start icon="mdi-calendar" />
                    {{ currentDate }}
                  </v-chip>
                </div>
              </v-card-text>
            </v-card>
          </v-col>
        </v-row>

        <!-- Stats Cards -->
        <v-row>
          <v-col v-for="stat in stats" :key="stat.title" cols="12" sm="6" md="3">
            <v-card elevation="2" class="stat-card">
              <v-card-text>
                <div class="d-flex align-center justify-space-between">
                  <div>
                    <div class="text-h4 font-weight-bold mb-1">{{ stat.value }}</div>
                    <div class="text-subtitle-2 text-grey-lighten-1">{{ stat.title }}</div>
                  </div>
                  <v-icon :icon="stat.icon" size="48" :color="stat.color" class="stat-icon" />
                </div>
                <v-progress-linear 
                  v-if="stat.progress" 
                  :model-value="stat.progress" 
                  :color="stat.color"
                  height="6"
                  class="mt-3"
                />
              </v-card-text>
            </v-card>
          </v-col>
        </v-row>

        <!-- Tasks Section -->
        <v-row>
          <v-col cols="12">
            <v-card elevation="2">
              <v-card-title class="d-flex align-center justify-space-between pa-4">
                <div>
                  <v-icon icon="mdi-format-list-checkbox" class="mr-2" />
                  <span class="text-h6">Мои задачи</span>
                </div>
                <v-btn color="primary" variant="flat" prepend-icon="mdi-plus" @click="openTaskDialog">
                  Добавить задачу
                </v-btn>
              </v-card-title>
              
              <v-divider></v-divider>
              
              <v-list lines="two">
                <v-list-item 
                  v-for="task in tasks" 
                  :key="task.id"
                  :class="{ 'completed-task': task.completed }"
                  class="task-item"
                >
                  <template v-slot:prepend>
                    <v-checkbox 
                      v-model="task.completed" 
                      :color="task.priority === 'high' ? 'error' : 'primary'"
                      hide-details
                      @change="toggleTask(task)"
                    />
                  </template>
                  
                  <v-list-item-title :class="{ 'text-decoration-line-through': task.completed }" class="font-weight-medium">
                    {{ task.title }}
                  </v-list-item-title>
                  
                  <v-list-item-subtitle>
                    <div class="d-flex align-center mt-1">
                      <v-chip :color="getPriorityColor(task.priority)" size="small" class="mr-2">
                        {{ getPriorityText(task.priority) }}
                      </v-chip>
                      <span class="text-caption">
                        <v-icon icon="mdi-calendar" size="12" class="mr-1" />
                        {{ task.dueDate }}
                      </span>
                    </div>
                  </v-list-item-subtitle>
                  
                  <template v-slot:append>
                    <v-btn icon variant="text" size="small" @click="deleteTask(task.id)">
                      <v-icon icon="mdi-delete" size="18" />
                    </v-btn>
                  </template>
                </v-list-item>
              </v-list>
              
              <v-card-actions v-if="tasks.length === 0" class="justify-center pa-4">
                <div class="text-center text-grey">
                  <v-icon icon="mdi-check-all" size="48" />
                  <div class="mt-2">Нет активных задач</div>
                  <v-btn color="primary" variant="text" class="mt-2" @click="openTaskDialog">
                    Создать задачу
                  </v-btn>
                </div>
              </v-card-actions>
            </v-card>
          </v-col>
        </v-row>

        <!-- Quick Stats Section -->
        <v-row class="mt-4">
          <v-col cols="12" md="6">
            <v-card elevation="2">
              <v-card-title class="pa-4">
                <v-icon icon="mdi-chart-box" class="mr-2" />
                <span class="text-h6">Статистика задач</span>
              </v-card-title>
              <v-divider></v-divider>
              <v-card-text class="pa-4">
                <v-list>
                  <v-list-item>
                    <template v-slot:prepend>
                      <v-icon icon="mdi-playlist-check" color="info" />
                    </template>
                    <v-list-item-title>Активные задачи</v-list-item-title>
                    <template v-slot:append>
                      <div class="text-h6 font-weight-bold">{{ activeTasksCount }}</div>
                    </template>
                  </v-list-item>
                  
                  <v-list-item>
                    <template v-slot:prepend>
                      <v-icon icon="mdi-check-circle" color="success" />
                    </template>
                    <v-list-item-title>Выполненные задачи</v-list-item-title>
                    <template v-slot:append>
                      <div class="text-h6 font-weight-bold">{{ completedTasksCount }}</div>
                    </template>
                  </v-list-item>
                  
                  <v-list-item>
                    <template v-slot:prepend>
                      <v-icon icon="mdi-chart-progress" color="secondary" />
                    </template>
                    <v-list-item-title>Общий прогресс</v-list-item-title>
                    <template v-slot:append>
                      <div class="text-h6 font-weight-bold">{{ overallProgress }}%</div>
                    </template>
                  </v-list-item>
                </v-list>
                
                <v-progress-linear 
                  :model-value="overallProgress" 
                  color="primary"
                  height="8"
                  rounded
                  class="mt-4"
                />
              </v-card-text>
            </v-card>
          </v-col>

          <v-col cols="12" md="6">
            <v-card elevation="2">
              <v-card-title class="pa-4">
                <v-icon icon="mdi-flag" class="mr-2" />
                <span class="text-h6">Распределение по приоритетам</span>
              </v-card-title>
              <v-divider></v-divider>
              <v-card-text class="pa-4">
                <v-list>
                  <v-list-item>
                    <template v-slot:prepend>
                      <v-icon icon="mdi-flag" color="error" />
                    </template>
                    <v-list-item-title>Высокий приоритет</v-list-item-title>
                    <template v-slot:append>
                      <div class="text-h6 font-weight-bold">{{ highPriorityCount }}</div>
                    </template>
                    <v-progress-linear 
                      :model-value="(highPriorityCount / tasks.length) * 100" 
                      color="error"
                      height="4"
                      class="mt-2"
                    />
                  </v-list-item>
                  
                  <v-list-item>
                    <template v-slot:prepend>
                      <v-icon icon="mdi-flag" color="warning" />
                    </template>
                    <v-list-item-title>Средний приоритет</v-list-item-title>
                    <template v-slot:append>
                      <div class="text-h6 font-weight-bold">{{ mediumPriorityCount }}</div>
                    </template>
                    <v-progress-linear 
                      :model-value="(mediumPriorityCount / tasks.length) * 100" 
                      color="warning"
                      height="4"
                      class="mt-2"
                    />
                  </v-list-item>
                  
                  <v-list-item>
                    <template v-slot:prepend>
                      <v-icon icon="mdi-flag" color="success" />
                    </template>
                    <v-list-item-title>Низкий приоритет</v-list-item-title>
                    <template v-slot:append>
                      <div class="text-h6 font-weight-bold">{{ lowPriorityCount }}</div>
                    </template>
                    <v-progress-linear 
                      :model-value="(lowPriorityCount / tasks.length) * 100" 
                      color="success"
                      height="4"
                      class="mt-2"
                    />
                  </v-list-item>
                </v-list>
              </v-card-text>
            </v-card>
          </v-col>
        </v-row>
      </v-container>
    </v-main>

    <!-- Task Creation Dialog -->
    <v-dialog v-model="dialog" max-width="500px">
      <v-card>
        <v-card-title class="bg-primary pa-4">
          <span class="text-h6">Создать новую задачу</span>
          <v-spacer></v-spacer>
          <v-btn icon variant="text" @click="dialog = false">
            <v-icon>mdi-close</v-icon>
          </v-btn>
        </v-card-title>
        
        <v-card-text class="pa-4">
          <v-text-field
            v-model="newTask.title"
            label="Название задачи"
            variant="outlined"
            :rules="[v => !!v || 'Название обязательно']"
          />
          
          <v-select
            v-model="newTask.priority"
            label="Приоритет"
            :items="priorityOptions"
            variant="outlined"
          />
          
          <v-text-field
            v-model="newTask.dueDate"
            label="Срок выполнения"
            type="date"
            variant="outlined"
          />
        </v-card-text>
        
        <v-card-actions class="pa-4">
          <v-spacer></v-spacer>
          <v-btn variant="text" @click="dialog = false">Отмена</v-btn>
          <v-btn color="primary" @click="addTask">Создать</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <!-- Snackbar Notifications -->
    <v-snackbar v-model="snackbar.show" :color="snackbar.color" timeout="3000">
      {{ snackbar.text }}
      <template v-slot:actions>
        <v-btn variant="text" icon @click="snackbar.show = false">
          <v-icon>mdi-close</v-icon>
        </v-btn>
      </template>
    </v-snackbar>
  </v-app>
</template>

<script setup>
import { ref, computed } from 'vue'

// Theme Management
const currentTheme = ref('dark')

const themeIcon = computed(() => {
  return currentTheme.value === 'dark' ? 'mdi-weather-sunny' : 'mdi-weather-night'
})

const themeText = computed(() => {
  return currentTheme.value === 'dark' ? 'Светлая тема' : 'Темная тема'
})

const toggleTheme = () => {
  currentTheme.value = currentTheme.value === 'dark' ? 'light' : 'dark'
}

const drawer = ref(false)
const dialog = ref(false)

// Stats Data
const stats = ref([
  { title: 'Всего проектов', value: '12', icon: 'mdi-folder', color: 'primary', progress: null },
  { title: 'Активные задачи', value: '0', icon: 'mdi-playlist-check', color: 'info', progress: null },
  { title: 'Выполнено', value: '0', icon: 'mdi-check-circle', color: 'success', progress: null },
  { title: 'Общий прогресс', value: '0%', icon: 'mdi-chart-progress', color: 'secondary', progress: 0 }
])

// Tasks Data
const tasks = ref([
  {
    id: 1,
    title: 'Завершить дизайн дашборда',
    completed: false,
    priority: 'high',
    dueDate: '2024-01-20'
  },
  {
    id: 2,
    title: 'Настроить интеграцию API',
    completed: false,
    priority: 'medium',
    dueDate: '2024-01-22'
  },
  {
    id: 3,
    title: 'Провести код-ревью',
    completed: true,
    priority: 'low',
    dueDate: '2024-01-18'
  },
  {
    id: 4,
    title: 'Подготовить презентацию',
    completed: false,
    priority: 'high',
    dueDate: '2024-01-21'
  }
])

// New Task Form
const newTask = ref({
  title: '',
  priority: 'medium',
  dueDate: ''
})

const priorityOptions = [
  { title: 'Высокий', value: 'high' },
  { title: 'Средний', value: 'medium' },
  { title: 'Низкий', value: 'low' }
]

// Snackbar
const snackbar = ref({
  show: false,
  text: '',
  color: 'success'
})

// Computed properties for statistics
const activeTasksCount = computed(() => {
  return tasks.value.filter(t => !t.completed).length
})

const completedTasksCount = computed(() => {
  return tasks.value.filter(t => t.completed).length
})

const overallProgress = computed(() => {
  if (tasks.value.length === 0) return 0
  return Math.round((completedTasksCount.value / tasks.value.length) * 100)
})

const highPriorityCount = computed(() => {
  return tasks.value.filter(t => t.priority === 'high').length
})

const mediumPriorityCount = computed(() => {
  return tasks.value.filter(t => t.priority === 'medium').length
})

const lowPriorityCount = computed(() => {
  return tasks.value.filter(t => t.priority === 'low').length
})

// Current Date
const currentDate = computed(() => {
  const date = new Date()
  return date.toLocaleDateString('ru-RU', { 
    day: 'numeric', 
    month: 'long', 
    year: 'numeric' 
  })
})

// Priority Helpers
const getPriorityColor = (priority) => {
  const colors = { high: 'error', medium: 'warning', low: 'success' }
  return colors[priority]
}

const getPriorityText = (priority) => {
  const texts = { high: 'Высокий', medium: 'Средний', low: 'Низкий' }
  return texts[priority]
}

// Task Management
const toggleTask = (task) => {
  const message = task.completed ? 'Задача выполнена! 🎉' : 'Задача возобновлена'
  snackbar.value = { show: true, text: message, color: 'success' }
  updateStats()
}

const deleteTask = (taskId) => {
  tasks.value = tasks.value.filter(t => t.id !== taskId)
  snackbar.value = { show: true, text: 'Задача удалена', color: 'error' }
  updateStats()
}

const openTaskDialog = () => {
  newTask.value = { title: '', priority: 'medium', dueDate: '' }
  dialog.value = true
}

const addTask = () => {
  if (!newTask.value.title) return
  
  const task = {
    id: Date.now(),
    title: newTask.value.title,
    completed: false,
    priority: newTask.value.priority,
    dueDate: newTask.value.dueDate || new Date().toISOString().split('T')[0]
  }
  
  tasks.value.unshift(task)
  dialog.value = false
  snackbar.value = { show: true, text: 'Задача создана', color: 'success' }
  updateStats()
}

const updateStats = () => {
  stats.value[1].value = activeTasksCount.value
  stats.value[2].value = completedTasksCount.value
  stats.value[3].value = `${overallProgress.value}%`
  stats.value[3].progress = overallProgress.value
}

// Initialize stats
updateStats()
</script>

<style scoped>
.gradient-card {
  background: linear-gradient(135deg, rgb(var(--v-theme-primary)) 0%, rgb(var(--v-theme-secondary)) 100%);
  color: white;
}

.stat-card {
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  cursor: pointer;
}

.stat-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.12);
}

.stat-icon {
  opacity: 0.7;
  transition: opacity 0.3s ease;
}

.stat-card:hover .stat-icon {
  opacity: 1;
}

.task-item {
  transition: background-color 0.2s ease;
}

.task-item:hover {
  background-color: rgba(var(--v-theme-primary), 0.05);
}

.completed-task {
  opacity: 0.7;
}

:deep(.v-list-item__prepend) {
  margin-right: 16px;
}

:deep(.v-chip) {
  font-size: 11px;
}
</style>