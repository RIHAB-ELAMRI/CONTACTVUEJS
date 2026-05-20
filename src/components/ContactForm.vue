<template>
  <div class="form-container">
    <div class="form-header">
      <h2>
        <svg v-if="contact" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7"></path>
          <path d="M18.5 2.5a2.121 2.121 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z"></path>
        </svg>
        <svg v-else viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M16 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"></path>
          <circle cx="8.5" cy="7" r="4"></circle>
          <line x1="20" y1="8" x2="20" y2="14"></line>
          <line x1="23" y1="11" x2="17" y2="11"></line>
        </svg>
        {{ contact ? 'Edit Contact' : 'New Contact' }}
      </h2>
      <button @click="$emit('cancel')" class="btn-close">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <line x1="18" y1="6" x2="6" y2="18"></line>
          <line x1="6" y1="6" x2="18" y2="18"></line>
        </svg>
      </button>
    </div>
    
    <form @submit.prevent="submit">
      <div class="form-group">
        <label>
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"></path>
            <circle cx="12" cy="7" r="4"></circle>
          </svg>
          Name
        </label>
        <input 
          v-model="formData.name" 
          type="text" 
          placeholder="Enter name"
          :class="{ error: errors.name }"
        >
        <span v-if="errors.name" class="error-text">{{ errors.name }}</span>
      </div>
      
      <div class="form-group">
        <label>
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"></path>
            <polyline points="22,6 12,13 2,6"></polyline>
          </svg>
          Email
        </label>
        <input 
          v-model="formData.email" 
          type="email" 
          placeholder="Enter email"
          :class="{ error: errors.email }"
        >
        <span v-if="errors.email" class="error-text">{{ errors.email }}</span>
      </div>
      
      <div class="form-group">
        <label>
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"></path>
          </svg>
          Phone
        </label>
        <input 
          v-model="formData.phone" 
          type="tel" 
          placeholder="Enter phone"
          :class="{ error: errors.phone }"
        >
        <span v-if="errors.phone" class="error-text">{{ errors.phone }}</span>
      </div>
      
      <div class="form-actions">
        <button type="submit" class="btn-submit">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <polyline points="20 6 9 17 4 12"></polyline>
          </svg>
          {{ contact ? 'Update' : 'Add Contact' }}
        </button>
        <button type="button" @click="$emit('cancel')" class="btn-cancel">
          Cancel
        </button>
      </div>
    </form>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'

const props = defineProps({
  contact: { type: Object, default: null }
})

const emit = defineEmits(['submit', 'cancel'])

const formData = ref({ name: '', email: '', phone: '' })
const errors = ref({ name: '', email: '', phone: '' })

watch(() => props.contact, (newContact) => {
  if (newContact) {
    formData.value = { ...newContact }
  } else {
    formData.value = { name: '', email: '', phone: '' }
  }
  errors.value = { name: '', email: '', phone: '' }
}, { immediate: true })

const validateForm = () => {
  let valid = true
  errors.value = { name: '', email: '', phone: '' }
  
  if (!formData.value.name.trim()) {
    errors.value.name = 'Name is required'
    valid = false
  }
  
  if (!formData.value.email.trim()) {
    errors.value.email = 'Email is required'
    valid = false
  } else {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
    if (!emailRegex.test(formData.value.email)) {
      errors.value.email = 'Invalid email format'
      valid = false
    }
  }
  
  if (!formData.value.phone.trim()) {
    errors.value.phone = 'Phone is required'
    valid = false
  }
  
  return valid
}

const submit = () => {
  if (!validateForm()) return
  emit('submit', { ...formData.value })
}
</script>

<style scoped>
.form-container {
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(20px);
  border: 2px solid rgba(236, 72, 153, 0.2);
  border-radius: 24px;
  padding: 1.75rem;
  margin-bottom: 2rem;
  box-shadow: 0 8px 30px rgba(244, 114, 182, 0.15);
}

.form-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
}

.form-header h2 {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  margin: 0;
  color: #831843;
  font-size: 1.35rem;
  font-weight: 700;
}

.form-header svg {
  width: 26px;
  height: 26px;
  color: #ec4899;
}

.btn-close {
  width: 38px;
  height: 38px;
  border: none;
  border-radius: 12px;
  background: linear-gradient(135deg, #fbcfe8, #f9a8d4);
  color: #be185d;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
}

.btn-close:hover {
  background: linear-gradient(135deg, #f9a8d4, #ec4899);
  color: white;
  transform: rotate(90deg);
}

.btn-close svg {
  width: 18px;
  height: 18px;
}

form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.form-group label {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.9rem;
  font-weight: 600;
  color: #be185d;
}

.form-group label svg {
  width: 16px;
  height: 16px;
}

.form-group input {
  padding: 0.9rem 1rem;
  background: #fdf2f8;
  border: 2px solid rgba(236, 72, 153, 0.15);
  border-radius: 14px;
  color: #831843;
  font-size: 1rem;
  font-weight: 500;
  transition: all 0.3s ease;
}

.form-group input::placeholder {
  color: #f472b6;
  font-weight: 400;
}

.form-group input:focus {
  outline: none;
  border-color: #ec4899;
  background: white;
  box-shadow: 0 0 0 4px rgba(236, 72, 153, 0.1);
}

.form-group input.error {
  border-color: #ef4444;
  background: #fef2f2;
}

.error-text {
  font-size: 0.8rem;
  color: #dc2626;
  font-weight: 500;
}

.form-actions {
  display: flex;
  gap: 1rem;
  margin-top: 0.5rem;
}

button[type="submit"] {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  padding: 0.9rem 1.5rem;
  background: linear-gradient(135deg, #f9a8d4, #ec4899);
  color: white;
  border: none;
  border-radius: 50px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: 700;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(236, 72, 153, 0.3);
}

button[type="submit"]:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(236, 72, 153, 0.4);
}

button[type="submit"] svg {
  width: 18px;
  height: 18px;
}

.btn-cancel {
  padding: 0.9rem 1.5rem;
  background: transparent;
  color: #be185d;
  border: 2px solid rgba(236, 72, 153, 0.3);
  border-radius: 50px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: 600;
  transition: all 0.3s ease;
}

.btn-cancel:hover {
  background: rgba(244, 114, 182, 0.1);
  border-color: #ec4899;
}
</style>