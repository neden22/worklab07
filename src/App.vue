<template>
  <div class="container-fluid app-page">

    <div class="row min-vh-100">

      <!-- ЛІВА ЧАСТИНА -->

      <div
        class="col-md-5 left-side d-flex justify-content-center align-items-center"
      >

        <div class="hello-box">

          <h1>Привіт, мій друже!</h1>

          <p>
            Ласкаво просимо до Vue.js Todo List
          </p>

        </div>

      </div>

      <!-- ПРАВА ЧАСТИНА -->

      <div
        class="col-md-7 d-flex justify-content-center align-items-center"
      >

        <div class="card todo-card">

          <div class="card-body">

            <h1 class="text-center todo-title">
              Список завдань
            </h1>

            <!-- INPUT -->

            <div
              class="d-flex flex-column flex-sm-row justify-content-between mt-4"
            >

              <div class="col-sm-9">

                <input
                  type="text"
                  class="form-control"
                  placeholder="Введіть нове завдання"
                  v-model="newTask"
                  @keyup.enter="addTask"
                  :disabled="tasks.length > 9"
                />

              </div>

              <div class="mt-3 mt-sm-0">

                <button
                  type="button"
                  class="btn btn-primary"
                  @click="addTask"
                  :disabled="tasks.length > 9"
                >

                  Додати

                </button>

              </div>

            </div>

            <!-- TASKS -->

            <div class="mt-3">

              <div
                class="card item-card mt-2"
                v-for="(task, index) in tasks"
                :key="index"
              >

                <div class="card-body">

                  <div class="d-flex justify-content-between">

                    <input
                      class="form-check-input"
                      type="checkbox"
                      v-model="task.isDone"
                    />

                    <div>

                      <p
                        class="fw-semibold task-text"
                        :class="{ done: task.isDone }"
                      >

                        {{ task.description }}

                      </p>

                    </div>

                    <div>

                      <button
                        type="button"
                        class="btn btn-danger"
                        @click="deleteTask(index)"
                      >

                        Видалити

                      </button>

                    </div>

                  </div>

                </div>

              </div>

              <hr />

              <!-- FOOTER -->

              <div
                class="d-flex flex-column flex-sm-row justify-content-between"
              >

                <div>

                  <p class="fw-bold">

                    У вас є {{ pendingTasks }}
                    невирішених завдань

                  </p>

                </div>

                <div>

                  <button
                    type="button"
                    class="btn btn-warning"
                    @click="deleteAllTasks"
                    v-show="tasks.length > 0"
                  >

                    Видалити всі

                  </button>

                </div>

              </div>

            </div>

          </div>

        </div>

      </div>

    </div>

  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from "vue";

export default {
  name: "App",

  setup() {

    const newTask = ref("");

    const tasks = ref([
      {
        description: "Опанувати React.js",
        isDone: false,
      },
      {
        description: "Опанувати TypeScript",
        isDone: false,
      },
      {
        description: "Опанувати Node.js",
        isDone: false,
      },
      {
        description: "Опанувати JavaScript",
        isDone: true,
      },
      {
        description: "Опанувати Git та GitHub",
        isDone: true,
      },
      {
        description: "Опанувати HTML та CSS",
        isDone: true,
      },
    ]);

    const addTask = () => {

      if (!newTask.value) return;

      tasks.value.unshift({
        description: newTask.value,
        isDone: false,
      });

      localStorage.setItem(
        "tasks",
        JSON.stringify(tasks.value)
      );

      newTask.value = "";

    };

    const deleteTask = (index) => {

      tasks.value.splice(index, 1);

      localStorage.setItem(
        "tasks",
        JSON.stringify(tasks.value)
      );

    };

    const deleteAllTasks = () => {

      tasks.value = [];

      localStorage.removeItem("tasks");

    };

    const pendingTasks = computed(() => {

      return tasks.value.filter(
        (x) => x.isDone === false
      ).length;

    });

    watch(
      tasks,
      () => {

        if (tasks.value.length > 10) {

          alert("Можна додати не більше 10 завдань!");

        }

      },
      { deep: true }
    );

    onMounted(() => {

      if (localStorage.tasks) {

        tasks.value = JSON.parse(
          localStorage.getItem("tasks")
        ) || [];

      }

    });

    return {
      newTask,
      tasks,
      addTask,
      deleteTask,
      deleteAllTasks,
      pendingTasks,
    };

  },
};
</script>

<style>
@import url("https://fonts.googleapis.com/css2?family=Roboto+Mono&display=swap");

body {
  margin: 0;
  font-family: "Roboto Mono", monospace;
  background: silver;
}

/* MAIN */

.app-page {
  overflow-x: hidden;
}

/* LEFT */

.left-side {
  background: linear-gradient(
    135deg,
    #440c7e,
    #a813ff
  );

  color: white;
}

.hello-box {
  text-align: center;
  padding: 40px;
}

.hello-box h1 {
  font-size: 52px;
  margin-bottom: 20px;
}

.hello-box p {
  font-size: 20px;
}

/* RIGHT */

.todo-card {
  width: 95%;
  max-width: 850px;
}

.todo-title {
  color: #a813ff;
}

/* BUTTONS */

.btn-primary {
  background-color: #a813ff;
  border: none;
}

.btn-danger {
  background-color: #5f8dba;
  border: none;
}

.btn-warning {
  background-color: #440c7e;
  color: white;
  border: none;
}

/* TASKS */

.item-card {
  background-color: #440c7e;
  color: white;
}

.task-text {
  margin: 0;
}

.done {
  text-decoration: line-through;
  opacity: 0.7;
}

/* MOBILE */

@media (max-width: 768px) {

  .left-side {
    min-height: 250px;
  }

  .hello-box h1 {
    font-size: 36px;
  }

}
</style>