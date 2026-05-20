<template>
  <div class="app">
    <div class="background-effects">
      <div class="bg-blob blob-1"></div>
      <div class="bg-blob blob-2"></div>
      <div class="bg-blob blob-3"></div>
    </div>
    
    <header class="header">
      <div class="header-left">
        <div class="logo-icon">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"></path>
          </svg>
        </div>
        <div class="header-text">
          <h1>My Contacts</h1>
          <span class="subtitle">{{ contacts.length }} friends</span>
        </div>
      </div>
      <button v-if="!showForm" @click="openAddForm" class="btn-add">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <line x1="12" y1="5" x2="12" y2="19"></line>
          <line x1="5" y1="12" x2="19" y2="12"></line>
        </svg>
        Add New
      </button>
    </header>

    <Transition name="form-slide">
      <ContactForm 
        v-if="showForm" 
        :contact="editingContact"
        @submit="handleSubmit"
        @cancel="closeForm"
      />
    </Transition>

    <div v-if="loading" class="loading-container">
      <div class="spinner"></div>
      <p>Loading...</p>
    </div>
    
    <div v-else-if="error" class="error-container">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <circle cx="12" cy="12" r="10"></circle>
        <line x1="12" y1="8" x2="12" y2="12"></line>
        <line x1="12" y1="16" x2="12.01" y2="16"></line>
      </svg>
      <p>{{ error }}</p>
      <button @click="fetchContacts" class="retry-btn">Try Again</button>
    </div>
    
    <div v-else-if="contacts.length === 0" class="empty-state">
      <div class="empty-icon">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
          <path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"></path>
        </svg>
      </div>
      <h3>No contacts yet!</h3>
      <p>Start adding your friends</p>
      <button @click="openAddForm" class="btn-primary">Add First Contact</button>
    </div>
    
    <ContactList 
      v-else 
      :contacts="contacts"
      @edit="openEditForm"
      @delete="deleteContact"
    />
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import ContactForm from './components/ContactForm.vue'
import ContactList from './components/ContactList.vue'

const contacts = ref([])
const loading = ref(false)
const error = ref(null)
const showForm = ref(false)
const editingContact = ref(null)

const fetchContacts = async () => {
  loading.value = true
  error.value = null
  try {
    const res = await fetch('http://localhost:3000/contacts')
    if (!res.ok) throw new Error('Failed to load contacts')
    contacts.value = await res.json()
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
}

const openAddForm = () => {
  editingContact.value = null
  showForm.value = true
}

const openEditForm = (contact) => {
  editingContact.value = contact
  showForm.value = true
}

const closeForm = () => {
  showForm.value = false
  editingContact.value = null
}

const handleSubmit = async (formData) => {
  try {
    if (editingContact.value) {
      const res = await fetch(`http://localhost:3000/contacts/${editingContact.value.id}`, {
        method: 'PATCH',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(formData)
      })
      if (!res.ok) throw new Error('Failed to update contact')
      const updated = await res.json()
      const idx = contacts.value.findIndex(c => c.id === updated.id)
      if (idx !== -1) contacts.value[idx] = updated
    } else {
      const res = await fetch('http://localhost:3000/contacts', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(formData)
      })
      if (!res.ok) throw new Error('Failed to add contact')
      const newContact = await res.json()
      contacts.value.push(newContact)
    }
    closeForm()
  } catch (err) {
    alert(err.message)
  }
}

const deleteContact = async (contact) => {
  if (!confirm(`Delete "${contact.name}"?`)) return
  try {
    const res = await fetch(`http://localhost:3000/contacts/${contact.id}`, {
      method: 'DELETE'
    })
    if (!res.ok) throw new Error('Failed to delete contact')
    contacts.value = contacts.value.filter(c => c.id !== contact.id)
  } catch (err) {
    alert(err.message)
  }
}

onMounted(() => {
  fetchContacts()
})
</script>

<style scoped>
.app {
  min-height: 100vh;
  padding: 2rem;
  position: relative;
  overflow: hidden;
}

.background-effects {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: -1;
}

.bg-blob {
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
  opacity: 0.6;
}

.blob-1 {
  width: 400px;
  height: 400px;
  background: linear-gradient(135deg, #f9a8d4, #f472b6);
  top: -100px;
  right: -100px;
}

.blob-2 {
  width: 300px;
  height: 300px;
  background: linear-gradient(135deg, #c4b5fd, #a78bfa);
  bottom: 10%;
  left: -50px;
}

.blob-3 {
  width: 250px;
  height: 250px;
  background: linear-gradient(135deg, #fbcfe8, #f9a8d4);
  top: 50%;
  right: 10%;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
  padding-bottom: 1.5rem;
  border-bottom: 2px solid rgba(244, 114, 182, 0.3);
}

.header-left {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.logo-icon {
  width: 48px;
  height: 48px;
  background: linear-gradient(135deg, #f9a8d4, #ec4899);
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 4px 15px rgba(236, 72, 153, 0.3);
}

.logo-icon svg {
  width: 24px;
  height: 24px;
  color: white;
}

.header-text h1 {
  font-size: 1.75rem;
  font-weight: 700;
  color: #831843;
  margin: 0;
}

.subtitle {
  font-size: 0.9rem;
  color: #be185d;
  font-weight: 500;
}

.btn-add {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.75rem 1.5rem;
  background: linear-gradient(135deg, #f9a8d4, #ec4899);
  color: white;
  border: none;
  border-radius: 50px;
  cursor: pointer;
  font-size: 0.95rem;
  font-weight: 600;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(236, 72, 153, 0.3);
}

.btn-add:hover {
  transform: translateY(-2px) scale(1.02);
  box-shadow: 0 6px 20px rgba(236, 72, 153, 0.4);
}

.btn-add svg {
  width: 18px;
  height: 18px;
}

.loading-container, .error-container, .empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 4rem 2rem;
  text-align: center;
}

.loading-container p, .error-container p, .empty-state p {
  color: #9d174d;
  margin-top: 1rem;
  font-size: 1.1rem;
}

.empty-icon {
  width: 100px;
  height: 100px;
  background: linear-gradient(135deg, #fbcfe8, #f9a8d4);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 1.5rem;
  box-shadow: 0 8px 30px rgba(244, 114, 182, 0.3);
}

.empty-icon svg {
  width: 50px;
  height: 50px;
  color: #ec4899;
}

.empty-state h3 {
  color: #831843;
  font-size: 1.5rem;
  margin: 0 0 0.5rem 0;
}

.btn-primary {
  margin-top: 1.5rem;
  padding: 0.875rem 2rem;
  background: linear-gradient(135deg, #c4b5fd, #a78bfa);
  color: white;
  border: none;
  border-radius: 50px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: 600;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(167, 139, 250, 0.4);
}

.btn-primary:hover {
  transform: translateY(-2px);
}

.spinner {
  width: 50px;
  height: 50px;
  border: 4px solid rgba(244, 114, 182, 0.2);
  border-top-color: #ec4899;
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

.error-container svg {
  width: 60px;
  height: 60px;
  color: #f87171;
}

.retry-btn {
  margin-top: 1rem;
  padding: 0.75rem 1.5rem;
  background: transparent;
  color: #ec4899;
  border: 2px solid #ec4899;
  border-radius: 50px;
  cursor: pointer;
  font-weight: 600;
  transition: all 0.3s ease;
}

.retry-btn:hover {
  background: #ec4899;
  color: white;
}

.form-slide-enter-active,
.form-slide-leave-active {
  transition: all 0.4s ease;
}

.form-slide-enter-from,
.form-slide-leave-to {
  opacity: 0;
  transform: translateY(-30px) scale(0.95);
}
</style>