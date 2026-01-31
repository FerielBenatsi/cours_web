# 📚 Cours Complet - Partie 3: Gestion d'État avec Zustand & Concepts Avancés

# 3. Zustand (Gestion d'État Globale)

## 3.1 Pourquoi Zustand?

### Le Problème: Props Drilling

```javascript
// ❌ Props Drilling - passer les props à travers plusieurs niveaux
function App() {
  const [user, setUser] = useState({ nom: "Alice" })
  
  return <Dashboard user={user} setUser={setUser} />
}

function Dashboard({ user, setUser }) {
  return <Sidebar user={user} setUser={setUser} />
}

function Sidebar({ user, setUser }) {
  return <UserMenu user={user} setUser={setUser} />
}

function UserMenu({ user, setUser }) {
  return <p>{user.nom}</p>
}
```

### La Solution: State Global avec Zustand

```javascript
// ✅ Avec Zustand - accès direct au state partout
// store.js
import { create } from 'zustand'

const useUserStore = create((set) => ({
  user: { nom: "Alice" },
  setUser: (user) => set({ user })
}))

// N'importe quel composant
function UserMenu() {
  const user = useUserStore(state => state.user)
  return <p>{user.nom}</p>
}
```

---

## 3.2 Créer un Store Zustand

### Store Simple

```javascript
// stores/counterStore.js
import { create } from 'zustand'

export const useCounterStore = create((set) => ({
  // State initial
  count: 0,
  
  // Actions (fonctions pour modifier le state)
  increment: () => set((state) => ({ count: state.count + 1 })),
  decrement: () => set((state) => ({ count: state.count - 1 })),
  reset: () => set({ count: 0 }),
  
  // Action avec paramètre
  setCount: (value) => set({ count: value }),
}))
```

### Utiliser le Store

```javascript
// Composant.jsx
import { useCounterStore } from './stores/counterStore'

function Compteur() {
  // Sélectionner ce dont on a besoin
  const count = useCounterStore(state => state.count)
  const increment = useCounterStore(state => state.increment)
  const decrement = useCounterStore(state => state.decrement)
  
  // Ou tout sélectionner
  const { count, increment, decrement } = useCounterStore()
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={increment}>+</button>
      <button onClick={decrement}>-</button>
    </div>
  )
}
```

---

## 3.3 Store Complexe

### Store avec Objet et Tableaux

```javascript
// stores/todoStore.js
import { create } from 'zustand'

export const useTodoStore = create((set, get) => ({
  // State
  todos: [],
  filter: 'all', // 'all', 'active', 'completed'
  
  // Actions
  addTodo: (text) => set((state) => ({
    todos: [
      ...state.todos,
      { id: Date.now(), text, completed: false }
    ]
  })),
  
  toggleTodo: (id) => set((state) => ({
    todos: state.todos.map((todo) =>
      todo.id === id ? { ...todo, completed: !todo.completed } : todo
    )
  })),
  
  deleteTodo: (id) => set((state) => ({
    todos: state.todos.filter((todo) => todo.id !== id)
  })),
  
  setFilter: (filter) => set({ filter }),
  
  // Getters (fonctions qui calculent des valeurs dérivées)
  getFilteredTodos: () => {
    const state = get()
    switch (state.filter) {
      case 'active':
        return state.todos.filter(t => !t.completed)
      case 'completed':
        return state.todos.filter(t => t.completed)
      default:
        return state.todos
    }
  },
  
  getStats: () => {
    const todos = get().todos
    return {
      total: todos.length,
      completed: todos.filter(t => t.completed).length,
      active: todos.filter(t => !t.completed).length
    }
  }
}))
```

### Utilisation

```javascript
function TodoList() {
  const { todos, filter, addTodo, toggleTodo, deleteTodo, setFilter, getFilteredTodos } = useTodoStore()
  
  const filteredTodos = getFilteredTodos()
  
  return (
    <div>
      {/* Filtres */}
      <button onClick={() => setFilter('all')}>Tous</button>
      <button onClick={() => setFilter('active')}>Actifs</button>
      <button onClick={() => setFilter('completed')}>Terminés</button>
      
      {/* Liste */}
      {filteredTodos.map(todo => (
        <div key={todo.id}>
          <input 
            type="checkbox"
            checked={todo.completed}
            onChange={() => toggleTodo(todo.id)}
          />
          <span>{todo.text}</span>
          <button onClick={() => deleteTodo(todo.id)}>X</button>
        </div>
      ))}
    </div>
  )
}
```

---

## 3.4 ⭐ Store du Projet Planning

### Structure Complète

```javascript
// lib/scheduleStore.js
import { create } from 'zustand'
import { INITIAL_SLOTS, SPECIALTIES } from './data'

export const useScheduleStore = create((set, get) => ({
  // ===== STATE =====
  slots: INITIAL_SLOTS,
  selectedUnits: new Set(),
  selectedSpecialty: null,
  selectedGroup: null,
  selectedSemester: 'S1',
  editMode: false,
  draggedSlot: null,
  
  // ===== ACTIONS =====
  
  // Sélectionner/Désélectionner une UE
  toggleUnit: (unitId) => set((state) => {
    const newSelected = new Set(state.selectedUnits)
    if (newSelected.has(unitId)) {
      newSelected.delete(unitId)
    } else {
      newSelected.add(unitId)
    }
    return { selectedUnits: newSelected }
  }),
  
  // Changer de spécialité
  selectSpecialty: (specialtyId) => set((state) => {
    const specialty = SPECIALTIES.find(s => s.id === specialtyId)
    if (!specialty) return state
    
    // Sélectionner toutes les UE du semestre
    const newSelectedUnits = new Set(
      specialty.units
        .filter(u => u.semester === state.selectedSemester)
        .map(u => u.id)
    )
    
    return {
      selectedSpecialty: specialtyId,
      selectedGroup: specialty.groups[0] || null,
      selectedUnits: newSelectedUnits
    }
  }),
  
  // Changer de semestre
  selectSemester: (semester) => set((state) => {
    const specialty = SPECIALTIES.find(s => s.id === state.selectedSpecialty)
    if (!specialty) return { selectedSemester: semester }
    
    const newSelectedUnits = new Set(
      specialty.units
        .filter(u => u.semester === semester)
        .map(u => u.id)
    )
    
    return {
      selectedSemester: semester,
      selectedUnits: newSelectedUnits
    }
  }),
  
  // Basculer le mode édition
  toggleEditMode: () => set((state) => ({ 
    editMode: !state.editMode 
  })),
  
  // Déplacer un créneau (drag & drop)
  moveSlot: (slotId, day, startHour) => set((state) => ({
    slots: state.slots.map((slot) =>
      slot.id === slotId 
        ? { ...slot, day, startHour } 
        : slot
    )
  })),
  
  // Ajouter un créneau
  addSlot: (slotData) => set((state) => ({
    slots: [
      ...state.slots,
      { ...slotData, id: `slot-${Date.now()}` }
    ]
  })),
  
  // Modifier un créneau
  updateSlot: (slotId, updates) => set((state) => ({
    slots: state.slots.map((slot) =>
      slot.id === slotId 
        ? { ...slot, ...updates } 
        : slot
    )
  })),
  
  // Supprimer un créneau
  deleteSlot: (slotId) => set((state) => ({
    slots: state.slots.filter((slot) => slot.id !== slotId)
  })),
  
  // ===== GETTERS =====
  
  // Obtenir les créneaux visibles (filtrés)
  getVisibleSlots: () => {
    const state = get()
    return state.slots.filter((slot) => {
      // Filtrer par UE sélectionnée
      if (!state.selectedUnits.has(slot.unitId)) return false
      
      // Filtrer par spécialité
      if (slot.specialtyId !== state.selectedSpecialty) return false
      
      // Filtrer par groupe (si sélectionné)
      if (state.selectedGroup && slot.group !== state.selectedGroup) {
        return false
      }
      
      return true
    })
  },
  
  // Obtenir les données de la spécialité sélectionnée
  getSelectedSpecialtyData: () => {
    const state = get()
    return SPECIALTIES.find(s => s.id === state.selectedSpecialty)
  }
}))
```

### Explication des Concepts

```javascript
// 1. set() - Modifier le state
set({ editMode: true })  // Remplace editMode

set((state) => ({ 
  count: state.count + 1  // Accède au state actuel
}))

// 2. get() - Lire le state
const getVisibleSlots = () => {
  const state = get()  // Obtenir tout le state
  return state.slots.filter(...)
}

// 3. Set() - Pour les ensembles JavaScript
const newSet = new Set(state.selectedUnits)
newSet.add(unitId)      // Ajouter
newSet.delete(unitId)   // Supprimer
newSet.has(unitId)      // Vérifier

// 4. Immuabilité - Ne jamais modifier directement
// ❌ Mauvais
state.slots.push(newSlot)

// ✅ Bon
set((state) => ({
  slots: [...state.slots, newSlot]
}))
```

---

## 3.5 Optimisation des Sélecteurs

### Problème de Performance

```javascript
// ❌ Mauvais - Tout le composant se re-render si n'importe quelle valeur change
function Composant() {
  const store = useScheduleStore()
  
  return <div>{store.selectedSpecialty}</div>
}

// ✅ Bon - Re-render seulement si selectedSpecialty change
function Composant() {
  const selectedSpecialty = useScheduleStore(state => state.selectedSpecialty)
  
  return <div>{selectedSpecialty}</div>
}
```

### Sélecteurs Multiples

```javascript
// ✅ Sélectionner plusieurs valeurs
function Composant() {
  const { selectedSpecialty, selectedGroup } = useScheduleStore(
    state => ({
      selectedSpecialty: state.selectedSpecialty,
      selectedGroup: state.selectedGroup
    })
  )
  
  return (
    <div>
      <p>Spécialité: {selectedSpecialty}</p>
      <p>Groupe: {selectedGroup}</p>
    </div>
  )
}
```

---

# 4. Concepts Avancés du Projet

## 4.1 Drag and Drop

### Principe

1. **onDragStart** - Quand on commence à glisser
2. **onDragOver** - Quand on survole une zone de drop
3. **onDrop** - Quand on lâche l'élément
4. **onDragEnd** - Quand le glissement se termine

### Implémentation

```javascript
// TimeSlotCard.jsx
function TimeSlotCard({ slot }) {
  const { setDraggedSlot } = useScheduleStore()
  
  const handleDragStart = (e) => {
    // Enregistrer quel élément est glissé
    setDraggedSlot(slot)
    e.dataTransfer.effectAllowed = 'move'
  }
  
  const handleDragEnd = () => {
    // Nettoyer après le drop
    setDraggedSlot(null)
  }
  
  return (
    <div
      draggable={true}
      onDragStart={handleDragStart}
      onDragEnd={handleDragEnd}
    >
      {slot.unitName}
    </div>
  )
}

// ScheduleGrid.jsx
function ScheduleGrid() {
  const { draggedSlot, moveSlot } = useScheduleStore()
  
  const handleDragOver = (e, day, hour) => {
    e.preventDefault()  // Nécessaire pour permettre le drop
    e.dataTransfer.dropEffect = 'move'
  }
  
  const handleDrop = (e, day, hour) => {
    e.preventDefault()
    
    if (draggedSlot) {
      // Déplacer le créneau
      moveSlot(draggedSlot.id, day, hour)
    }
  }
  
  return (
    <div
      onDragOver={(e) => handleDragOver(e, day, hour)}
      onDrop={(e) => handleDrop(e, day, hour)}
    >
      {/* Cellule de la grille */}
    </div>
  )
}
```

### Feedback Visuel

```javascript
function ScheduleGrid() {
  const [dragOverCell, setDragOverCell] = useState(null)
  
  const handleDragOver = (e, day, hour) => {
    e.preventDefault()
    setDragOverCell({ day, hour })  // Enregistrer la cellule survolée
  }
  
  const handleDragLeave = () => {
    setDragOverCell(null)  // Effacer le survol
  }
  
  return (
    <div
      onDragOver={(e) => handleDragOver(e, day, hour)}
      onDragLeave={handleDragLeave}
      className={dragOverCell?.day === day ? 'highlight' : ''}
    >
      {/* Cellule */}
    </div>
  )
}
```

---

## 4.2 Modales et Dialogues

### Modal Simple

```javascript
function Modal({ isOpen, onClose, children }) {
  if (!isOpen) return null
  
  return (
    <div className="modal-overlay" onClick={onClose}>
      <div className="modal-content" onClick={(e) => e.stopPropagation()}>
        {children}
        <button onClick={onClose}>Fermer</button>
      </div>
    </div>
  )
}

// Utilisation
function App() {
  const [isOpen, setIsOpen] = useState(false)
  
  return (
    <div>
      <button onClick={() => setIsOpen(true)}>Ouvrir Modal</button>
      
      <Modal isOpen={isOpen} onClose={() => setIsOpen(false)}>
        <h2>Contenu de la modal</h2>
        <p>Lorem ipsum...</p>
      </Modal>
    </div>
  )
}
```

### ⭐ Modal du Projet

```javascript
// SlotEditDialog.jsx
function SlotEditDialog({ slot, onClose }) {
  const { addSlot, updateSlot } = useScheduleStore()
  const [formData, setFormData] = useState({
    unitId: slot?.unitId || '',
    day: slot?.day || 'Lundi',
    startHour: slot?.startHour || 8,
    // ...
  })
  
  const handleSubmit = (e) => {
    e.preventDefault()
    
    if (slot) {
      updateSlot(slot.id, formData)
    } else {
      addSlot(formData)
    }
    
    onClose()
  }
  
  return (
    <div className="modal-overlay">
      <div className="modal-content">
        <h2>{slot ? 'Modifier' : 'Créer'} un créneau</h2>
        
        <form onSubmit={handleSubmit}>
          <select
            value={formData.unitId}
            onChange={(e) => setFormData({
              ...formData,
              unitId: e.target.value
            })}
          >
            {/* Options */}
          </select>
          
          <button type="submit">Enregistrer</button>
          <button type="button" onClick={onClose}>Annuler</button>
        </form>
      </div>
    </div>
  )
}
```

---

## 4.3 Gestion des Formulaires

### Formulaire Contrôlé

```javascript
function Formulaire() {
  const [formData, setFormData] = useState({
    nom: '',
    email: '',
    age: 0
  })
  
  const handleChange = (e) => {
    const { name, value } = e.target
    setFormData({
      ...formData,
      [name]: value
    })
  }
  
  const handleSubmit = (e) => {
    e.preventDefault()
    console.log('Données:', formData)
  }
  
  return (
    <form onSubmit={handleSubmit}>
      <input
        name="nom"
        value={formData.nom}
        onChange={handleChange}
        placeholder="Nom"
      />
      
      <input
        name="email"
        type="email"
        value={formData.email}
        onChange={handleChange}
        placeholder="Email"
      />
      
      <input
        name="age"
        type="number"
        value={formData.age}
        onChange={handleChange}
        placeholder="Âge"
      />
      
      <button type="submit">Envoyer</button>
    </form>
  )
}
```

---

## 4.4 Export CSV

### Génération de CSV

```javascript
function exportToCSV() {
  const slots = getVisibleSlots()
  
  // 1. Créer l'en-tête
  const headers = ['Jour', 'Horaire', 'UE', 'Type', 'Enseignant', 'Salle']
  
  // 2. Créer les lignes
  const rows = slots.map(slot => [
    slot.day,
    `${slot.startHour}:00-${slot.startHour + 2}:00`,
    slot.unitName,
    slot.type,
    slot.teacher,
    slot.room
  ])
  
  // 3. Combiner en CSV
  const csvContent = [
    headers.join(';'),
    ...rows.map(row => row.join(';'))
  ].join('\n')
  
  // 4. Créer le fichier et télécharger
  const blob = new Blob(['\ufeff' + csvContent], { 
    type: 'text/csv;charset=utf-8;' 
  })
  
  const link = document.createElement('a')
  link.href = URL.createObjectURL(blob)
  link.download = 'planning.csv'
  link.click()
  
  // 5. Nettoyer
  URL.revokeObjectURL(link.href)
}
```

---

Continuons avec jQuery et les exercices...
