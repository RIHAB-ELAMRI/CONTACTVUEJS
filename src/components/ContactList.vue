<template>
  <div class="contact-list">
    <TransitionGroup name="list" tag="div" class="list-container">
      <ContactItem 
        v-for="contact in contacts" 
        :key="contact.id" 
        :contact="contact"
        @edit="$emit('edit', $event)"
        @delete="$emit('delete', $event)"
      />
    </TransitionGroup>
  </div>
</template>

<script setup>
import ContactItem from './ContactItem.vue'

defineProps({
  contacts: { type: Array, required: true }
})
defineEmits(['edit', 'delete'])
</script>

<style scoped>
.contact-list {
  width: 100%;
}

.list-container {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.list-enter-active,
.list-leave-active {
  transition: all 0.3s ease;
}

.list-enter-from,
.list-leave-to {
  opacity: 0;
  transform: translateX(-20px);
}

.list-move {
  transition: transform 0.3s ease;
}
</style>