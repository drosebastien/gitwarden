<script setup>
import { ref, onMounted, computed } from 'vue'
import BaseLayout from '@/components/layout/BaseLayout.vue'
import GitLabGroupInput from '@/components/GitLabGroupInput.vue'
import RepositoryPatternInput from '@/components/RepositoryPatternInput.vue'
import PaeUpdateLabelView from '@/components/PaeUpdateLabelView.vue'
import { usePaeStore } from '@/stores/pae'
import { useAuthStore } from '@/stores/auth'
import { mapWithConcurrency } from '@/utils/async'
import { getProjectCommits } from '@/services/gitlab/api'

const paeStore = usePaeStore()
const authStore = useAuthStore()

onMounted(() => {
  paeStore.load(authStore.accessToken)
})

// ==================================================================
//                        Repositories path
// ==================================================================

const gitlabGroup = ref(null)

function gitLabGroupChanged(group) {
  gitlabGroup.value = group
}

// ==================================================================
//                         Courses & groups
// ==================================================================

const selectedCourse = ref('')
const selectedGroup = ref('')

const courseStudents = computed(() => paeStore.getStudents(selectedCourse.value))
const courseGroupsWithStudentCount = computed(() =>
  paeStore.getCourseGroupsWithStudentCount(selectedCourse.value),
)

function courseChanged() {
  selectedGroup.value = ''
}

// ==================================================================
//                            students
// ==================================================================

const studentsText = ref('')

const selectedPaeStudents = computed(() =>
  paeStore.getStudents(selectedCourse.value, selectedGroup.value || null),
)

function loadStudentsFromPae() {
  studentsText.value = selectedPaeStudents.value.join('\n')
}

const studentsRaw = computed(() => {
  return [
    ...new Set(
      studentsText.value
        .split(/[\s,;]+/)
        .map((value) => value.trim())
        .filter(Boolean),
    ),
  ]
})

const students = computed(() => studentsRaw.value.filter((v) => /^\d{5}$/.test(v)))
const invalidStudents = computed(() => studentsRaw.value.filter((v) => !/^\d{5}$/.test(v)))

function studentsChanged() {
  resetLoading()
}

// ==================================================================
//                       repositories pattern
// ==================================================================

const repositoryPattern = ref('projet-g{m}')
const patternIsValid = ref(false)

function patternChanged(isValid) {
  patternIsValid.value = isValid
}

const repositories = computed( () => {
  if (! patternIsValid.value) return []

  return students.value.map(
    (matricule) => ({
      matricule,
      name: repositoryPattern.value.replace('{m}', matricule),
    })
  )
})

// ==================================================================
//                            Load projects
// ==================================================================

const projectsLoading = ref(false)
const projectsWithCommits = ref([])
const loadedProjectCount = ref(0)
const loadingProgression = computed(() => (
  Math.round(loadedProjectCount.value / repositories.value.length * 100)
))
const loadingError = ref()

function resetLoading() {
  projectsWithCommits.value = []
  loadedProjectCount.value = 0
}

const canLoad = computed(() => {
  if (!gitlabGroup.value) return false
  if (students.value.length === 0) return false
  if (!patternIsValid.value) return false

  return true
})

async function loadProjectsWithCommits() {
  if (!canLoad.value) return

  try {
    projectsLoading.value = true
    projectsWithCommits.value = await mapWithConcurrency(
      repositories.value,
      10,
      async (repository) => {
        const projectPath = `${gitlabGroup.value.full_path}/${repository.name}`
        try {
          const commits = await getProjectCommits(authStore.accessToken, projectPath)

          return {
            repository: repository.name,
            commits
          }
        } catch(error) {
          return {
            repository: repository.name,
            error
          }
        }
      },
      (completed) => {
        loadedProjectCount.value = completed
      }
    )
  } catch (error) {
    console.error(error)
    loadingError.value = error

  } finally {
    projectsLoading.value = false
  }
}


function formatDate(dateStr) {
  const date = new Date(dateStr);
  return new Intl.DateTimeFormat("fr-BE", {
    dateStyle: "short",
    timeStyle: "short",
    timeZone: "Europe/Brussels",
  }).format(date)
}

</script>

<template>
  <BaseLayout>
    <header>
      <h1>Suivi de projets</h1>
      <p>Suivre l'avancée des projets.</p>
    </header>

    <section>
      <GitLabGroupInput @git-lab-group-selected="gitLabGroupChanged" />
      <p v-if="gitlabGroup">group : {{ gitlabGroup.name }}</p>
    </section>

    <section>
      <h2>2. Étudiants</h2>
      <p>Chargez les matricules depuis le PAE ou saisissez-les directement.</p>

      <PaeUpdateLabelView />
      <template v-if="paeStore.loaded">
        <div>
          <label for="course">Cours</label>

          <select id="course" v-model="selectedCourse" @change="courseChanged">
            <option value="">Sélectionner un cours…</option>

            <option v-for="course in paeStore.courses" :key="course" :value="course">
              {{ course }}
            </option>
          </select>
        </div>

        <div>
          <label for="student-group">Groupe <small>(optionnel)</small></label>

          <select id="student-group" v-model="selectedGroup" :disabled="!selectedCourse">
            <option value="">Tous les groupes — {{ courseStudents.length }} étudiants</option>

            <option
              v-for="group in courseGroupsWithStudentCount"
              :key="group.name"
              :value="group.name"
            >
              {{ group.name }} — {{ group.count }} étudiants
            </option>
          </select>
        </div>
        <div>
          <button type="button" :disabled="!selectedCourse" @click="loadStudentsFromPae">
            Charger les matricules
          </button>
        </div>
        <div>
          <label for="students">Matricules</label>

          <textarea
            id="students"
            v-model="studentsText"
            rows="12"
            placeholder="60192;13041,13123 14123&#10;60990&#10;60991&#10;60992"
            @input="studentsChanged"
          />

          <p>
            <strong>{{ students.length }}</strong> étudiant(s) dans la liste.
          </p>
          <div v-if="invalidStudents.length">
            ⚠️ Certaines entrées sont invalides et seront ignorées. Un matricule doit contenir
            exactement 5 chiffres, par exemple 61234.
            <ul>
              <li v-for="student in invalidStudents" :key="student">
                {{ student }}
              </li>
            </ul>
          </div>
        </div>
      </template>
    </section>
    <section>
      <h2>4. Nom des dépôts</h2>
      <RepositoryPatternInput v-model="repositoryPattern" @validity-changed="patternChanged" />
    </section>
    <button :disabled="!canLoad" @click="loadProjectsWithCommits">
      {{
        projectsLoading
          ? "Chargement en cours"
          : `Charger ${repositories.length} projets`
      }}
    </button>
    <section v-if="projectsLoading || loadedProjectCount">
      <h2>5. Dashboard des dépôts</h2>
      <div>
        <p>Chargement {{ loadedProjectCount }} / {{ repositories.length }} — {{ loadingProgression }} %</p>
        <progress :max="repositories.length" :value="loadedProjectCount">
          {{ repositories.length / loadedProjectCount }} %
        </progress>
        <p v-if="loadingError">
          {{ loadingError }}
        </p>
      </div>

      <div v-for="repo in projectsWithCommits" :key="repo">
        <h3>{{ repo.repository }}</h3>
        <p v-if="repo.error">
          {{ repo.error }}
        </p>
        <table v-else>
          <tr>
            <th>Title</th>
            <th>Auteur</th>
            <th>Date</th>
            <th>Identifiant</th>
            <th>#+</th>
            <th>#-</th>
            <th>#total</th></tr>
          <tr v-for="commit in repo.commits" :key="commit">
            <td>{{ commit.title }}</td>
            <td>{{ commit.author_name }}</td>
            <td>{{ formatDate(commit.authored_date) }}</td>
            <td><a :href="commit.web_url">{{ commit.short_id }}</a></td>
            <td>{{ commit.stats.additions }}</td>
            <td>{{ commit.stats.deletions }}</td>
            <td>{{ commit.stats.total }}</td>
          </tr>
        </table>
      </div>
    </section>
  </BaseLayout>
</template>

<style scoped>
table {
  font-family: Arial, Helvetica, sans-serif;
  border-collapse: collapse;
  width: 100%;
}

td, th {
  border: 1px solid #ddd;
  padding: 8px;
}

tr:nth-child(even){background-color: #f2f2f2;}

tr:hover {background-color: #ddd;}

th {
  padding-top: 12px;
  padding-bottom: 12px;
  text-align: left;
  background-color: #04AA6D;
  color: white;
}
</style>
