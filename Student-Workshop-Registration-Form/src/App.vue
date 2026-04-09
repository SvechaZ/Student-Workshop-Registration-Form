<template>
  <div class="min-h-screen bg-slate-50">
    <!-- Header -->
    <div class="bg-white border-b border-slate-200">
      <div class="max-w-4xl mx-auto px-6 py-8">
        <p class="text-blue-600 font-semibold text-xs uppercase tracking-wide mb-2">Hands-on Lab</p>
        <h1 class="text-3xl font-bold text-slate-900 mb-2">Student Workshop Registration Form</h1>
        <p class="text-slate-600 text-sm leading-relaxed">Practice styling form controls, focus states, and validation feedback with Vue.js and Tailwind CSS.</p>
      </div>
    </div>

    <!-- Form Container -->
    <div class="max-w-4xl mx-auto px-6 py-8">
      <form @submit.prevent="submitForm" class="bg-white rounded-lg shadow p-8">
        
        <!-- Full Name and Student ID -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-6">
          <div>
            <label for="fullName" class="block text-sm font-semibold text-slate-700 mb-2">
              Full Name <span class="text-red-500">*</span>
            </label>
            <input
              v-model="form.fullName"
              @blur="validateField('fullName')"
              type="text"
              id="fullName"
              placeholder="Enter your full name"
              :class="getInputClass('fullName')"
              class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 transition text-slate-800"
            />
            <p v-if="errors.fullName" class="text-red-500 text-xs mt-1">{{ errors.fullName }}</p>
          </div>

          <div>
            <label for="studentId" class="block text-sm font-semibold text-slate-700 mb-2">
              Student ID <span class="text-red-500">*</span>
            </label>
            <input
              v-model="form.studentId"
              @blur="validateField('studentId')"
              type="text"
              id="studentId"
              placeholder="e.g. 6601234567"
              :class="getInputClass('studentId')"
              class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 transition text-slate-800"
            />
            <p v-if="errors.studentId" class="text-red-500 text-xs mt-1">{{ errors.studentId }}</p>
          </div>
        </div>

        <!-- Email and Password -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-6">
          <div>
            <label for="email" class="block text-sm font-semibold text-slate-700 mb-2">
              Email <span class="text-red-500">*</span>
            </label>
            <input
              v-model="form.email"
              @blur="validateField('email')"
              type="email"
              id="email"
              placeholder="yourname@example.com"
              :class="getInputClass('email')"
              class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 transition text-slate-800"
            />
            <p v-if="errors.email" class="text-red-500 text-xs mt-1">{{ errors.email }}</p>
          </div>

          <div>
            <label for="password" class="block text-sm font-semibold text-slate-700 mb-2">
              Password <span class="text-red-500">*</span>
            </label>
            <input
              v-model="form.password"
              @blur="validateField('password')"
              type="password"
              id="password"
              placeholder="At least 8 characters"
              :class="getInputClass('password')"
              class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 transition text-slate-800"
            />
            <p v-if="errors.password" class="text-red-500 text-xs mt-1">{{ errors.password }}</p>
          </div>
        </div>

        <!-- Program/Major and Workshop Track -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-6">
          <div>
            <label for="program" class="block text-sm font-semibold text-slate-700 mb-2">
              Program / Major <span class="text-red-500">*</span>
            </label>
            <select
              v-model="form.program"
              @blur="validateField('program')"
              id="program"
              :class="getInputClass('program')"
              class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 transition bg-white text-slate-800"
            >
              <option value="">Select your program</option>
              <option value="IT">Information Technology</option>
              <option value="CS">Computer Science</option>
              <option value="Business">Business</option>
              <option value="Engineering">Engineering</option>
            </select>
            <p v-if="errors.program" class="text-red-500 text-xs mt-1">{{ errors.program }}</p>
          </div>

          <div>
            <label for="track" class="block text-sm font-semibold text-slate-700 mb-2">
              Workshop Track <span class="text-red-500">*</span>
            </label>
            <select
              v-model="form.track"
              @blur="validateField('track')"
              id="track"
              :class="getInputClass('track')"
              class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 transition bg-white text-slate-800"
            >
              <option value="">Select a track</option>
              <option value="frontend">Frontend UI Development</option>
              <option value="backend">Backend API Design</option>
              <option value="ux">UX/UI Design</option>
              <option value="ai">AI for Productivity</option>
            </select>
            <p v-if="errors.track" class="text-red-500 text-xs mt-1">{{ errors.track }}</p>
          </div>
        </div>

        <!-- Year Level as Selectable Cards -->
        <div class="mb-6">
          <label class="block text-sm font-semibold text-slate-700 mb-3">
            Year Level <span class="text-red-500">*</span>
          </label>
          <div class="grid grid-cols-2 md:grid-cols-4 gap-3">
            <label
              v-for="year in yearLevels"
              :key="year.value"
              :class="[
                'p-4 border-2 rounded-lg cursor-pointer transition',
                form.yearLevel === year.value
                  ? 'border-blue-500 bg-blue-50'
                  : 'border-slate-200 bg-white hover:border-slate-300'
              ]"
            >
              <input
                type="radio"
                :value="year.value"
                v-model="form.yearLevel"
                class="sr-only"
              />
              <div class="text-center">
                <p class="font-semibold text-slate-900">{{ year.label }}</p>
                <p class="text-xs text-slate-600 mt-1">{{ year.description }}</p>
              </div>
            </label>
          </div>
          <p v-if="errors.yearLevel" class="text-red-500 text-xs mt-2">{{ errors.yearLevel }}</p>
        </div>

        <!-- Short Bio with Character Counter -->
        <div class="mb-6">
          <label for="bio" class="block text-sm font-semibold text-slate-700 mb-2">
            Short Bio
          </label>
          <textarea
            v-model="form.bio"
            id="bio"
            placeholder="Tell us about your interests..."
            rows="5"
            maxlength="200"
            class="w-full px-4 py-2 border border-slate-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 transition resize-none text-slate-800"
          ></textarea>
          <div class="mt-2 flex justify-between text-xs text-slate-600">
            <span>Optional: briefly describe your interests or previous experience.</span>
            <span>{{ form.bio.length }} / 200</span>
          </div>
        </div>

        <!-- Confirmation Checkbox -->
        <div class="mb-6">
          <label class="flex items-start">
            <input
              v-model="form.confirm"
              type="checkbox"
              class="w-4 h-4 mt-0.5 text-blue-600 border-slate-300 rounded cursor-pointer"
            />
            <span class="ml-3 text-sm text-slate-700">
              I confirm that the information provided is correct and I agree to participate in the workshop activities.
            </span>
          </label>
          <p v-if="errors.confirm" class="text-red-500 text-xs mt-1">{{ errors.confirm }}</p>
        </div>

        <!-- Tip -->
        <div class="bg-blue-50 border-l-4 border-blue-500 p-4 mb-8 rounded">
          <p class="text-sm text-slate-700">
            <span class="font-semibold">Tip:</span> Try submitting the form with missing fields to see validation feedback.
          </p>
        </div>

        <!-- Buttons -->
        <div class="flex gap-3 justify-end">
          <button
            type="button"
            @click="resetForm"
            class="px-6 py-2 text-slate-700 bg-slate-200 hover:bg-slate-300 rounded-lg font-semibold transition"
          >
            Reset Form
          </button>
          <button
            type="submit"
            class="px-6 py-2 text-white bg-blue-600 hover:bg-blue-700 rounded-lg font-semibold transition"
          >
            Submit Registration
          </button>
        </div>
      </form>
    </div>

    <!-- Success Modal -->
    <SuccessModal :isOpen="showSuccessModal" @close="closeModal" />
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
import SuccessModal from './components/SuccessModal.vue'

const showSuccessModal = ref(false)

const form = reactive({
  fullName: '',
  studentId: '',
  email: '',
  password: '',
  program: '',
  track: '',
  yearLevel: '',
  bio: '',
  confirm: false
})

const errors = reactive({
  fullName: '',
  studentId: '',
  email: '',
  password: '',
  program: '',
  track: '',
  yearLevel: '',
  confirm: ''
})

const yearLevels = [
  { value: 'year1', label: 'Year 1', description: 'Beginner student level' },
  { value: 'year2', label: 'Year 2', description: 'Intermediate foundation' },
  { value: 'year3', label: 'Year 3', description: 'Project-focused stage' },
  { value: 'year4', label: 'Year 4', description: 'Internship or capstone stage' }
]

const validateField = (fieldName) => {
  errors[fieldName] = ''

  switch (fieldName) {
    case 'fullName':
      if (!form.fullName.trim()) {
        errors.fullName = 'Full name is required.'
      }
      break
    case 'studentId':
      if (!form.studentId.trim()) {
        errors.studentId = 'Student ID is required.'
      }
      break
    case 'email':
      if (!form.email.trim()) {
        errors.email = 'Email is required.'
      } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email)) {
        errors.email = 'Please enter a valid email.'
      }
      break
    case 'password':
      if (!form.password) {
        errors.password = 'Password is required.'
      } else if (form.password.length < 8) {
        errors.password = 'Password must be at least 8 characters.'
      }
      break
    case 'program':
      if (!form.program) {
        errors.program = 'Please select your program.'
      }
      break
    case 'track':
      if (!form.track) {
        errors.track = 'Please choose a workshop track.'
      }
      break
    case 'yearLevel':
      if (!form.yearLevel) {
        errors.yearLevel = 'Please select your year level.'
      }
      break
    case 'confirm':
      if (!form.confirm) {
        errors.confirm = 'You must confirm the information and agree to participate.'
      }
      break
  }
}

const validateAll = () => {
  Object.keys(form).forEach(key => {
    if (key !== 'bio') {
      validateField(key)
    }
  })

  return !Object.values(errors).some(error => error !== '')
}

const getInputClass = (fieldName) => {
  return errors[fieldName] ? 'border-red-500' : 'border-slate-200'
}

const submitForm = () => {
  if (validateAll()) {
    console.log('Form submitted:', form)
    showSuccessModal.value = true
    setTimeout(() => {
      resetForm()
    }, 1500)
  }
}

const resetForm = () => {
  form.fullName = ''
  form.studentId = ''
  form.email = ''
  form.password = ''
  form.program = ''
  form.track = ''
  form.yearLevel = ''
  form.bio = ''
  form.confirm = false

  Object.keys(errors).forEach(key => {
    errors[key] = ''
  })

  showSuccessModal.value = false
}

const closeModal = () => {
  showSuccessModal.value = false
}
</script>

<style scoped>
</style>
