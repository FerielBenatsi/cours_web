# 📚 Cours Complet - Partie 2: React Fondamentaux

# 2. React Fondamentaux {#react-fondamentaux}

## 2.1 Introduction à React

### Qu'est-ce que React?

React est une **bibliothèque JavaScript** pour créer des interfaces utilisateur (UI).

**Concepts clés:**
- **Composants**: Blocs réutilisables de l'interface
- **Déclaratif**: On décrit à quoi ressemble l'UI, React s'occupe du reste
- **Virtual DOM**: React optimise les mises à jour de l'interface

### Premier Composant

```javascript
// Composant simple
function Bonjour() {
  return <h1>Bonjour le monde!</h1>
}

// Avec des props
function Bonjour({ nom }) {
  return <h1>Bonjour {nom}!</h1>
}

// Utilisation
<Bonjour nom="Alice" />
```

---

## 2.2 JSX (JavaScript XML)

### Qu'est-ce que JSX?

JSX permet d'écrire du HTML dans JavaScript.

```javascript
// Ceci est du JSX
const element = <h1>Bonjour!</h1>

// Équivalent JavaScript pur
const element = React.createElement('h1', null, 'Bonjour!')
```

### Règles JSX Importantes

```javascript
// 1. Un seul élément parent
function Composant() {
  // ❌ Erreur: plusieurs éléments racine
  return (
    <h1>Titre</h1>
    <p>Paragraphe</p>
  )
  
  // ✅ Avec div
  return (
    <div>
      <h1>Titre</h1>
      <p>Paragraphe</p>
    </div>
  )
  
  // ✅ Avec Fragment (<> </>)
  return (
    <>
      <h1>Titre</h1>
      <p>Paragraphe</p>
    </>
  )
}

// 2. Utiliser className au lieu de class
<div className="container">  {/* ✅ */}
<div class="container">      {/* ❌ */}

// 3. Fermer toutes les balises
<input type="text" />  {/* ✅ */}
<br />                 {/* ✅ */}
<img src="..." />      {/* ✅ */}

// 4. Utiliser camelCase pour les attributs
<div onClick={handleClick}>  {/* ✅ */}
<div onclick={handleClick}>  {/* ❌ */}

// 5. Expressions JavaScript entre {}
const nom = "Alice"
<h1>Bonjour {nom}!</h1>
<p>2 + 2 = {2 + 2}</p>
<p>{user.age >= 18 ? "Majeur" : "Mineur"}</p>
```

### Expressions vs Statements

```javascript
function Composant({ age }) {
  return (
    <div>
      {/* ✅ Expressions (retournent une valeur) */}
      <p>{age >= 18 ? "Majeur" : "Mineur"}</p>
      <p>{user && user.nom}</p>
      <p>{[1, 2, 3].map(n => n * 2)}</p>
      
      {/* ❌ Statements (ne retournent pas de valeur) */}
      {/* <p>{if (age >= 18) { return "Majeur" }}</p> */}
      {/* <p>{for (let i = 0; i < 5; i++) { ... }}</p> */}
    </div>
  )
}
```

---

## 2.3 Props (Propriétés)

### Passer des Props

```javascript
// Composant parent
function App() {
  return (
    <div>
      <UserCard nom="Alice" age={25} actif={true} />
      <UserCard nom="Bob" age={30} actif={false} />
    </div>
  )
}

// Composant enfant
function UserCard(props) {
  return (
    <div>
      <h2>{props.nom}</h2>
      <p>Âge: {props.age}</p>
      <p>Statut: {props.actif ? "Actif" : "Inactif"}</p>
    </div>
  )
}

// Avec destructuration (recommandé)
function UserCard({ nom, age, actif }) {
  return (
    <div>
      <h2>{nom}</h2>
      <p>Âge: {age}</p>
      <p>Statut: {actif ? "Actif" : "Inactif"}</p>
    </div>
  )
}
```

### Props par Défaut

```javascript
function UserCard({ nom, age = 18, actif = true }) {
  return (
    <div>
      <h2>{nom}</h2>
      <p>Âge: {age}</p>
      <p>Statut: {actif ? "Actif" : "Inactif"}</p>
    </div>
  )
}

// Utilisation
<UserCard nom="Alice" />
// age sera 18, actif sera true
```

### Props Children

```javascript
function Card({ children }) {
  return (
    <div className="card">
      {children}
    </div>
  )
}

// Utilisation
<Card>
  <h2>Titre</h2>
  <p>Contenu de la carte</p>
</Card>
```

### ⭐ Exemple du Projet

```javascript
// Dans le projet
function TimeSlotCard({ slot }) {
  return (
    <div>
      <h3>{slot.unitName}</h3>
      <p>{slot.teacher}</p>
      <p>{slot.room}</p>
    </div>
  )
}

// Utilisation
<TimeSlotCard slot={monCreneau} />
```

---

## 2.4 State (État)

### useState Hook

```javascript
import { useState } from 'react'

function Compteur() {
  // Déclaration du state
  const [count, setCount] = useState(0)
  //     ↑         ↑              ↑
  //   valeur   fonction     valeur initiale
  //            pour modifier
  
  return (
    <div>
      <p>Compteur: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        Incrémenter
      </button>
    </div>
  )
}
```

### Plusieurs States

```javascript
function Formulaire() {
  const [nom, setNom] = useState('')
  const [age, setAge] = useState(0)
  const [actif, setActif] = useState(false)
  
  return (
    <div>
      <input 
        value={nom} 
        onChange={(e) => setNom(e.target.value)} 
      />
      <input 
        type="number"
        value={age} 
        onChange={(e) => setAge(parseInt(e.target.value))} 
      />
      <input 
        type="checkbox"
        checked={actif} 
        onChange={(e) => setActif(e.target.checked)} 
      />
    </div>
  )
}
```

### State d'Objet

```javascript
function Profil() {
  const [user, setUser] = useState({
    nom: '',
    age: 0,
    ville: ''
  })
  
  // Modifier une propriété
  const changerNom = (nouveauNom) => {
    setUser({
      ...user,        // Copier l'objet existant
      nom: nouveauNom // Modifier la propriété
    })
  }
  
  return (
    <div>
      <input 
        value={user.nom}
        onChange={(e) => changerNom(e.target.value)}
      />
    </div>
  )
}
```

### State de Tableau

```javascript
function TodoList() {
  const [todos, setTodos] = useState([])
  
  // Ajouter un élément
  const ajouterTodo = (texte) => {
    setTodos([...todos, { id: Date.now(), texte }])
  }
  
  // Supprimer un élément
  const supprimerTodo = (id) => {
    setTodos(todos.filter(todo => todo.id !== id))
  }
  
  // Modifier un élément
  const modifierTodo = (id, nouveauTexte) => {
    setTodos(todos.map(todo => 
      todo.id === id ? { ...todo, texte: nouveauTexte } : todo
    ))
  }
  
  return (
    <div>
      {todos.map(todo => (
        <div key={todo.id}>
          <span>{todo.texte}</span>
          <button onClick={() => supprimerTodo(todo.id)}>
            Supprimer
          </button>
        </div>
      ))}
    </div>
  )
}
```

### ⭐ Exemple du Projet

```javascript
// Dans ScheduleGrid.jsx
function ScheduleGrid() {
  const [dragOverCell, setDragOverCell] = useState(null)
  const [newSlotTarget, setNewSlotTarget] = useState(null)
  
  const handleDragOver = (e, day, hour) => {
    e.preventDefault()
    setDragOverCell({ day, hour })
  }
  
  return (
    <div>
      {/* ... */}
    </div>
  )
}
```

---

## 2.5 Événements

### Gérer les Événements

```javascript
function Bouton() {
  const handleClick = () => {
    console.log("Bouton cliqué!")
  }
  
  return (
    <button onClick={handleClick}>
      Cliquer
    </button>
  )
}

// Avec paramètre
function Liste() {
  const handleClick = (id) => {
    console.log("Item cliqué:", id)
  }
  
  return (
    <div>
      <button onClick={() => handleClick(1)}>Item 1</button>
      <button onClick={() => handleClick(2)}>Item 2</button>
    </div>
  )
}
```

### Événements Courants

```javascript
function Formulaire() {
  const [valeur, setValeur] = useState('')
  
  return (
    <div>
      {/* onChange - Changement de valeur */}
      <input 
        onChange={(e) => setValeur(e.target.value)}
        value={valeur}
      />
      
      {/* onClick - Clic */}
      <button onClick={() => console.log('Cliqué')}>
        Cliquer
      </button>
      
      {/* onSubmit - Soumission de formulaire */}
      <form onSubmit={(e) => {
        e.preventDefault()
        console.log('Formulaire soumis')
      }}>
        <button type="submit">Envoyer</button>
      </form>
      
      {/* onMouseEnter / onMouseLeave - Survol */}
      <div 
        onMouseEnter={() => console.log('Souris entrée')}
        onMouseLeave={() => console.log('Souris sortie')}
      >
        Survolez-moi
      </div>
      
      {/* onKeyDown - Touche pressée */}
      <input 
        onKeyDown={(e) => {
          if (e.key === 'Enter') {
            console.log('Entrée pressée')
          }
        }}
      />
    </div>
  )
}
```

### Event Object

```javascript
function Formulaire() {
  const handleSubmit = (event) => {
    event.preventDefault()  // Empêcher le rechargement de la page
    console.log('Formulaire soumis')
  }
  
  const handleChange = (event) => {
    const valeur = event.target.value
    const nom = event.target.name
    console.log(`${nom}: ${valeur}`)
  }
  
  return (
    <form onSubmit={handleSubmit}>
      <input name="nom" onChange={handleChange} />
      <button type="submit">Envoyer</button>
    </form>
  )
}
```

---

## 2.6 Rendu Conditionnel

### If/Else

```javascript
function Message({ estConnecte }) {
  if (estConnecte) {
    return <p>Bienvenue!</p>
  } else {
    return <p>Veuillez vous connecter</p>
  }
}
```

### Opérateur Ternaire

```javascript
function Message({ estConnecte }) {
  return (
    <div>
      {estConnecte ? (
        <p>Bienvenue!</p>
      ) : (
        <p>Veuillez vous connecter</p>
      )}
    </div>
  )
}
```

### && Operator

```javascript
function Message({ user }) {
  return (
    <div>
      {user && <p>Bonjour {user.nom}</p>}
      {/* Affiche seulement si user existe */}
    </div>
  )
}

// Avec plusieurs conditions
function Dashboard({ user, isAdmin }) {
  return (
    <div>
      {user && isAdmin && (
        <button>Panneau Admin</button>
      )}
    </div>
  )
}
```

### ⭐ Exemple du Projet

```javascript
// Dans TimeSlotCard.jsx
function TimeSlotCard({ slot }) {
  const { editMode } = useScheduleStore()
  
  return (
    <div>
      <p>{slot.unitName}</p>
      
      {editMode && (
        <div>
          <button onClick={handleEdit}>Modifier</button>
          <button onClick={handleDelete}>Supprimer</button>
        </div>
      )}
    </div>
  )
}
```

---

## 2.7 Listes et Keys

### Afficher une Liste

```javascript
function ListeFruits() {
  const fruits = ["Pomme", "Banane", "Orange"]
  
  return (
    <ul>
      {fruits.map((fruit, index) => (
        <li key={index}>{fruit}</li>
      ))}
    </ul>
  )
}
```

### Importance des Keys

```javascript
// ❌ Mauvais: utiliser l'index
<ul>
  {items.map((item, index) => (
    <li key={index}>{item.nom}</li>
  ))}
</ul>

// ✅ Bon: utiliser un ID unique
<ul>
  {items.map((item) => (
    <li key={item.id}>{item.nom}</li>
  ))}
</ul>
```

**Pourquoi?** Les keys aident React à identifier quels éléments ont changé, été ajoutés ou supprimés.

### ⭐ Exemple du Projet

```javascript
// Dans ScheduleGrid.jsx
function ScheduleGrid() {
  return (
    <div>
      {DAYS.map((day) => (
        <div key={day}>
          {TIME_SLOTS.map(({ hour }) => (
            <div key={`${day}-${hour}`}>
              {/* Contenu de la cellule */}
            </div>
          ))}
        </div>
      ))}
    </div>
  )
}
```

---

## 2.8 useEffect Hook

### Utilisation de Base

```javascript
import { useState, useEffect } from 'react'

function Composant() {
  const [count, setCount] = useState(0)
  
  // S'exécute après chaque rendu
  useEffect(() => {
    console.log('Composant rendu')
  })
  
  // S'exécute une seule fois (au montage)
  useEffect(() => {
    console.log('Composant monté')
  }, [])  // ← Tableau de dépendances vide
  
  // S'exécute quand count change
  useEffect(() => {
    console.log('Count a changé:', count)
  }, [count])  // ← count est une dépendance
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        Incrémenter
      </button>
    </div>
  )
}
```

### Nettoyage (Cleanup)

```javascript
function Timer() {
  const [seconds, setSeconds] = useState(0)
  
  useEffect(() => {
    // Démarrer le timer
    const interval = setInterval(() => {
      setSeconds(s => s + 1)
    }, 1000)
    
    // Fonction de nettoyage
    return () => {
      clearInterval(interval)
      console.log('Timer nettoyé')
    }
  }, [])
  
  return <p>Secondes: {seconds}</p>
}
```

### Cas d'Usage Courants

```javascript
function UserProfile({ userId }) {
  const [user, setUser] = useState(null)
  const [loading, setLoading] = useState(true)
  
  // Charger les données utilisateur
  useEffect(() => {
    async function chargerUser() {
      setLoading(true)
      const response = await fetch(`/api/users/${userId}`)
      const data = await response.json()
      setUser(data)
      setLoading(false)
    }
    
    chargerUser()
  }, [userId])  // Recharger quand userId change
  
  if (loading) return <p>Chargement...</p>
  
  return (
    <div>
      <h2>{user.nom}</h2>
      <p>{user.email}</p>
    </div>
  )
}
```

### ⭐ Exemple du Projet

```javascript
// Communication avec jQuery
function App() {
  useEffect(() => {
    // Écouter les événements de jQuery
    const handleDataUpdate = (event) => {
      console.log('Données reçues:', event.detail)
    }
    
    window.addEventListener('jquery-data-update', handleDataUpdate)
    
    // Nettoyage
    return () => {
      window.removeEventListener('jquery-data-update', handleDataUpdate)
    }
  }, [])
  
  return <div>...</div>
}
```

---

## 2.9 Custom Hooks

### Créer un Hook Personnalisé

```javascript
// useLocalStorage.js
import { useState, useEffect } from 'react'

function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    const saved = localStorage.getItem(key)
    return saved ? JSON.parse(saved) : initialValue
  })
  
  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value))
  }, [key, value])
  
  return [value, setValue]
}

// Utilisation
function Compteur() {
  const [count, setCount] = useLocalStorage('count', 0)
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        Incrémenter
      </button>
    </div>
  )
}
```

### Autre Exemple

```javascript
// useToggle.js
import { useState } from 'react'

function useToggle(initialValue = false) {
  const [value, setValue] = useState(initialValue)
  
  const toggle = () => setValue(!value)
  const setTrue = () => setValue(true)
  const setFalse = () => setValue(false)
  
  return [value, { toggle, setTrue, setFalse }]
}

// Utilisation
function Menu() {
  const [isOpen, { toggle, setFalse }] = useToggle(false)
  
  return (
    <div>
      <button onClick={toggle}>Menu</button>
      {isOpen && (
        <div>
          <p>Contenu du menu</p>
          <button onClick={setFalse}>Fermer</button>
        </div>
      )}
    </div>
  )
}
```

---

Continuons avec la partie 3...
