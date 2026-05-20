<template>
  <div class="contact-item" @mouseenter="hovered = true" @mouseleave="hovered = false">
    <div class="avatar" :style="{ background: `linear-gradient(135deg, ${colors[colorIndex]}, ${colors[(colorIndex + 3) % colors.length]})` }">
      {{ contact.name.charAt(0).toUpperCase() }}
    </div>
    <div class="contact-info">
      <strong>{{ contact.name }}</strong>
      <div class="contact-details">
        <span>
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"></path>
            <polyline points="22,6 12,13 2,6"></polyline>
          </svg>
          {{ contact.email }}
        </span>
        <span>
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"></path>
          </svg>
          {{ contact.phone }}
        </span>
      </div>
    </div>
    <div class="contact-actions" :class="{ visible: hovered }">
      <button @click="$emit('edit', contact)" class="btn-edit" title="Edit">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7"></path>
          <path d="M18.5 2.5a2.121 2.121 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z"></path>
        </svg>
      </button>
      <button @click="$emit('delete', contact)" class="btn-delete" title="Delete">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <polyline points="3 6 5 6 21 6"></polyline>
          <path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"></path>
        </svg>
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  contact: { type: Object, required: true }
})

defineEmits(['edit', 'delete'])

const hovered = ref(false)

const colors = [
  '#f472b6', '#ec4899', '#fb7185', '#f9a8d4',
  '#c4b5fd', '#a78bfa', '#818cf8', '#f0abfc'
]

const colorIndex = computed(() => {
  return props.contact.name.charCodeAt(0) % colors.length
})
</script>

<style scoped>
.contact-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem 1.25rem;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(20px);
  border: 2px solid rgba(244, 114, 182, 0.2);
  border-radius: 20px;
  margin-bottom: 0.75rem;
  transition: all 0.3s ease;
  box-shadow: 0 4px 20px rgba(244, 114, 182, 0.1);
}

.contact-item:hover {
  border-color: rgba(236, 72, 153, 0.4);
  transform: translateY(-3px) scale(1.01);
  box-shadow: 0 8px 30px rgba(244, 114, 182, 0.2);
}

.avatar {
  width: 52px;
  height: 52px;
  border-radius: 16px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.25rem;
  font-weight: 700;
  color: white;
  flex-shrink: 0;
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
}

.contact-info {
  flex: 1;
  min-width: 0;
}

.contact-info strong {
  display: block;
  font-size: 1.05rem;
  font-weight: 700;
  color: #831843;
  margin-bottom: 0.35rem;
}

.contact-details {
  display: flex;
  gap: 1.25rem;
  flex-wrap: wrap;
}

.contact-details span {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  font-size: 0.85rem;
  color: #be185d;
}

.contact-details svg {
  width: 14px;
  height: 14px;
}

.contact-actions {
  display: flex;
  gap: 0.5rem;
  opacity: 0;
  transform: translateX(10px);
  transition: all 0.3s ease;
}

.contact-item:hover .contact-actions {
  opacity: 1;
  transform: translateX(0);
}

.contact-actions button {
  width: 38px;
  height: 38px;
  border: none;
  border-radius: 12px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s ease;
}

.contact-actions svg {
  width: 16px;
  height: 16px;
}

.btn-edit {
  background: linear-gradient(135deg, #fbcfe8, #f9a8d4);
  color: #be185d;
  box-shadow: 0 2px 8px rgba(244, 114, 182, 0.3);
}

.btn-edit:hover {
  background: linear-gradient(135deg, #f9a8d4, #ec4899);
  color: white;
  transform: scale(1.1);
}

.btn-delete {
  background: linear-gradient(135deg, #fee2e2, #fecaca);
  color: #dc2626;
  box-shadow: 0 2px 8px rgba(239, 68, 68, 0.2);
}

.btn-delete:hover {
  background: linear-gradient(135deg, #fecaca, #ef4444);
  color: white;
  transform: scale(1.1);
}
</style>