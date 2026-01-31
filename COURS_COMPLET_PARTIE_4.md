# 📚 Cours Complet - Partie 4: jQuery & Exercices Pratiques

# 5. jQuery Essentiels {#jquery-essentiels}

## 5.1 Introduction à jQuery

### Qu'est-ce que jQuery?

jQuery est une **bibliothèque JavaScript** qui simplifie:
- La manipulation du DOM
- La gestion des événements
- Les animations
- Les requêtes AJAX

### Syntaxe de Base

```javascript
// JavaScript pur
document.getElementById('monId')
document.querySelector('.maClasse')
document.querySelectorAll('div')

// jQuery
$('#monId')           // Par ID
$('.maClasse')        // Par classe
$('div')              // Par balise
$('[name="email"]')   // Par attribut
```

### Charger jQuery

```html
<!-- Via CDN -->
<script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>

<!-- Attendre que le DOM soit prêt -->
<script>
$(document).ready(function() {
  console.log('jQuery prêt!')
})

// Version courte
$(function() {
  console.log('jQuery prêt!')
})
</script>
```

---

## 5.2 Sélecteurs jQuery

### Sélecteurs de Base

```javascript
// Par ID
$('#titre')

// Par classe
$('.card')

// Par balise
$('p')

// Combinaisons
$('div.card')          // div avec classe "card"
$('#menu ul li')       // li dans ul dans #menu
$('.active, .hover')   // Plusieurs classes
```

### Sélecteurs Avancés

```javascript
// Premier élément
$('li:first')
$('li').first()

// Dernier élément
$('li:last')
$('li').last()

// Nième élément (index commence à 0)
$('li:eq(2)')          // 3ème élément
$('li').eq(2)

// Paires/impaires
$('tr:even')           // Lignes paires (0, 2, 4...)
$('tr:odd')            // Lignes impaires (1, 3, 5...)

// Contient un texte
$('p:contains("hello")')

// A un enfant spécifique
$('div:has(img)')

// Visible/Caché
$(':visible')
$(':hidden')

// Formulaires
$(':input')            // Tous les inputs
$(':text')             // Input type="text"
$(':checkbox')         // Checkboxes
$(':checked')          // Éléments cochés
$(':selected')         // Options sélectionnées
```

---

## 5.3 Manipulation du DOM

### Contenu

```javascript
// Obtenir/Définir le texte
$('#titre').text()              // Obtenir
$('#titre').text('Nouveau')     // Définir

// Obtenir/Définir HTML
$('#div').html()                // Obtenir
$('#div').html('<p>HTML</p>')   // Définir

// Obtenir/Définir valeur (inputs)
$('#nom').val()                 // Obtenir
$('#nom').val('Alice')          // Définir
```

### Attributs

```javascript
// Obtenir/Définir un attribut
$('img').attr('src')                    // Obtenir
$('img').attr('src', 'image.jpg')       // Définir
$('img').attr({                         // Plusieurs
  src: 'image.jpg',
  alt: 'Description'
})

// Supprimer un attribut
$('img').removeAttr('alt')

// Data attributes
$('#user').data('id')                   // Obtenir data-id
$('#user').data('id', 123)              // Définir data-id
```

### Classes CSS

```javascript
// Ajouter une classe
$('.card').addClass('active')
$('.card').addClass('active highlight')  // Plusieurs

// Retirer une classe
$('.card').removeClass('active')

// Basculer une classe
$('.card').toggleClass('active')

// Vérifier si a une classe
$('.card').hasClass('active')  // true/false
```

### Styles CSS

```javascript
// Obtenir un style
$('#titre').css('color')

// Définir un style
$('#titre').css('color', 'red')

// Définir plusieurs styles
$('#titre').css({
  color: 'red',
  fontSize: '20px',
  backgroundColor: '#f0f0f0'
})
```

---

## 5.4 Manipulation de la Structure

### Ajouter des Éléments

```javascript
// Ajouter à la fin
$('#liste').append('<li>Nouvel item</li>')
$('<li>Nouvel item</li>').appendTo('#liste')

// Ajouter au début
$('#liste').prepend('<li>Premier item</li>')

// Ajouter après
$('#titre').after('<p>Paragraphe après</p>')

// Ajouter avant
$('#titre').before('<p>Paragraphe avant</p>')
```

### Supprimer des Éléments

```javascript
// Supprimer l'élément
$('#ancien').remove()

// Vider le contenu (garder l'élément)
$('#conteneur').empty()

// Détacher (peut être réutilisé)
const element = $('#item').detach()
$('#nouvelEndroit').append(element)
```

### Remplacer des Éléments

```javascript
// Remplacer par
$('#ancien').replaceWith('<div id="nouveau">Nouveau</div>')

// OU
$('<div id="nouveau">Nouveau</div>').replaceAll('#ancien')
```

### Cloner des Éléments

```javascript
// Cloner
const copie = $('#original').clone()
$('#destination').append(copie)

// Cloner avec événements
const copie = $('#original').clone(true)
```

---

## 5.5 Événements jQuery

### Événements de Base

```javascript
// Click
$('#bouton').click(function() {
  console.log('Cliqué!')
})

// Double-click
$('#element').dblclick(function() {
  console.log('Double-cliqué!')
})

// Survol
$('#element').hover(
  function() {
    console.log('Souris entrée')
  },
  function() {
    console.log('Souris sortie')
  }
)

// Focus/Blur (inputs)
$('#email').focus(function() {
  $(this).css('border', '2px solid blue')
})

$('#email').blur(function() {
  $(this).css('border', '1px solid #ccc')
})

// Change (inputs, selects)
$('#pays').change(function() {
  console.log('Valeur:', $(this).val())
})

// Submit (formulaires)
$('#formulaire').submit(function(e) {
  e.preventDefault()  // Empêcher la soumission
  console.log('Formulaire soumis')
})

// Keypress/Keydown/Keyup
$('#input').keypress(function(e) {
  console.log('Touche:', e.key)
})
```

### Méthode on() (Recommandée)

```javascript
// Syntaxe moderne
$('#bouton').on('click', function() {
  console.log('Cliqué')
})

// Plusieurs événements
$('#element').on('mouseenter mouseleave', function() {
  $(this).toggleClass('hover')
})

// Délégation d'événements (pour éléments dynamiques)
$('#liste').on('click', 'li', function() {
  console.log('Item cliqué:', $(this).text())
})

// Avec données
$('#bouton').on('click', { id: 123 }, function(e) {
  console.log('ID:', e.data.id)
})
```

### Retirer des Événements

```javascript
// Retirer tous les événements
$('#bouton').off('click')

// Retirer un handler spécifique
function monHandler() {
  console.log('Click')
}

$('#bouton').on('click', monHandler)
$('#bouton').off('click', monHandler)
```

### Événements Personnalisés

```javascript
// Déclencher un événement custom
$('#element').trigger('monEvenement')

// Écouter l'événement custom
$('#element').on('monEvenement', function(e, data) {
  console.log('Événement reçu:', data)
})

// Déclencher avec données
$('#element').trigger('monEvenement', { message: 'Hello' })
```

---

## 5.6 Animations jQuery

### Animations de Base

```javascript
// Hide/Show
$('#element').hide()           // Cacher instantanément
$('#element').show()           // Afficher instantanément
$('#element').hide(500)        // Cacher en 500ms
$('#element').show('slow')     // Afficher lentement (600ms)
$('#element').toggle()         // Basculer

// Slide
$('#element').slideUp()        // Glisser vers le haut
$('#element').slideDown()      // Glisser vers le bas
$('#element').slideToggle()    // Basculer

// Fade
$('#element').fadeIn()         // Apparition en fondu
$('#element').fadeOut()        // Disparition en fondu
$('#element').fadeToggle()     // Basculer
$('#element').fadeTo(500, 0.5) // Fondu vers opacité 0.5
```

### Animation Personnalisée

```javascript
// Animer des propriétés CSS
$('#box').animate({
  width: '200px',
  height: '200px',
  opacity: 0.5
}, 1000)  // Durée: 1000ms

// Avec callback
$('#box').animate({
  left: '100px'
}, 500, function() {
  console.log('Animation terminée!')
})

// Chaîner les animations
$('#box')
  .animate({ width: '200px' }, 500)
  .animate({ height: '200px' }, 500)
  .animate({ opacity: 0.5 }, 500)
```

### Contrôle des Animations

```javascript
// Arrêter l'animation
$('#element').stop()

// Arrêter et aller à la fin
$('#element').stop(true, true)

// Retarder
$('#element').delay(1000).fadeIn()

// File d'attente
$('#element').queue(function(next) {
  console.log('Action personnalisée')
  next()  // Continuer la file
})
```

---

## 5.7 AJAX avec jQuery

### GET Request

```javascript
// Méthode simple
$.get('https://api.example.com/users', function(data) {
  console.log('Données reçues:', data)
})

// Avec gestion d'erreur
$.get('https://api.example.com/users')
  .done(function(data) {
    console.log('Succès:', data)
  })
  .fail(function(error) {
    console.error('Erreur:', error)
  })
```

### POST Request

```javascript
// Envoyer des données
$.post('https://api.example.com/users', {
  nom: 'Alice',
  age: 25
}, function(response) {
  console.log('Réponse:', response)
})
```

### AJAX Complet

```javascript
$.ajax({
  url: 'https://api.example.com/users',
  method: 'GET',
  dataType: 'json',
  success: function(data) {
    console.log('Succès:', data)
  },
  error: function(xhr, status, error) {
    console.error('Erreur:', error)
  },
  complete: function() {
    console.log('Requête terminée')
  }
})

// POST avec AJAX
$.ajax({
  url: 'https://api.example.com/users',
  method: 'POST',
  data: JSON.stringify({ nom: 'Alice' }),
  contentType: 'application/json',
  success: function(response) {
    console.log('Créé:', response)
  }
})
```

---

## 5.8 ⭐ Intégration jQuery ↔ React

### Monter React depuis jQuery

```javascript
// Dans jQuery
$(document).ready(function() {
  // Ouvrir l'app React dans une modal
  $('#openPlanning').click(function() {
    $('#modal').fadeIn(300)
    
    // Monter React
    if (!window.planningRoot) {
      window.planningRoot = window.mountPlanningApp('planning-root')
    }
  })
  
  // Fermer la modal
  $('#closeModal').click(function() {
    $('#modal').fadeOut(300)
  })
})
```

### Communication jQuery → React

```javascript
// Dans jQuery
$('#sendData').click(function() {
  // Envoyer des données à React via API
  window.PlanningAppAPI.emit('data-update', {
    specialtyId: 'ia',
    semester: 'S1'
  })
})
```

### Communication React → jQuery

```javascript
// Dans React
useEffect(() => {
  // Écouter les événements de jQuery
  const handleJQueryEvent = (event) => {
    console.log('Données de jQuery:', event.detail)
  }
  
  window.addEventListener('jquery-event', handleJQueryEvent)
  
  return () => {
    window.removeEventListener('jquery-event', handleJQueryEvent)
  }
}, [])

// Envoyer vers jQuery
const notifierJQuery = () => {
  window.dispatchEvent(new CustomEvent('react-event', {
    detail: { message: 'Hello from React' }
  }))
}
```

---

# 6. Exercices Pratiques {#exercices-pratiques}

## 6.1 Exercices JavaScript

### Exercice 1: Manipulation de Tableaux

```javascript
// Données
const etudiants = [
  { nom: 'Alice', note: 85, specialite: 'IA' },
  { nom: 'Bob', note: 72, specialite: 'GL' },
  { nom: 'Charlie', note: 91, specialite: 'IA' },
  { nom: 'David', note: 68, specialite: 'SR' },
  { nom: 'Eve', note: 88, specialite: 'GL' }
]

// TODO:
// 1. Trouver tous les étudiants d'IA
const etudiantsIA = etudiants.filter(e => e.specialite === 'IA')

// 2. Calculer la moyenne des notes
const moyenne = etudiants.reduce((acc, e) => acc + e.note, 0) / etudiants.length

// 3. Trouver l'étudiant avec la meilleure note
const meilleur = etudiants.reduce((max, e) => 
  e.note > max.note ? e : max
)

// 4. Créer un tableau des noms en majuscules
const nomsMaj = etudiants.map(e => e.nom.toUpperCase())

// 5. Vérifier si tous ont réussi (note >= 60)
const tousReussis = etudiants.every(e => e.note >= 60)
```

### Exercice 2: Gestion d'Objets

```javascript
// TODO: Créer un objet utilisateur avec méthodes
const user = {
  nom: 'Alice',
  age: 25,
  email: 'alice@example.com',
  
  // Méthode pour se présenter
  sePresenter() {
    return `Je m'appelle ${this.nom} et j'ai ${this.age} ans`
  },
  
  // Méthode pour vieillir
  anniversaire() {
    this.age++
  }
}

console.log(user.sePresenter())
user.anniversaire()
console.log(user.age)  // 26
```

---

## 6.2 Exercices React

### Exercice 3: Compteur Simple

```javascript
// TODO: Créer un compteur avec +/- et reset
function Compteur() {
  const [count, setCount] = useState(0)
  
  return (
    <div>
      <h2>Compteur: {count}</h2>
      <button onClick={() => setCount(count + 1)}>+</button>
      <button onClick={() => setCount(count - 1)}>-</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </div>
  )
}
```

### Exercice 4: Liste de Todos

```javascript
// TODO: Créer une liste de todos avec ajout/suppression
function TodoApp() {
  const [todos, setTodos] = useState([])
  const [input, setInput] = useState('')
  
  const ajouterTodo = () => {
    if (input.trim()) {
      setTodos([...todos, { id: Date.now(), texte: input }])
      setInput('')
    }
  }
  
  const supprimerTodo = (id) => {
    setTodos(todos.filter(todo => todo.id !== id))
  }
  
  return (
    <div>
      <input
        value={input}
        onChange={(e) => setInput(e.target.value)}
        onKeyPress={(e) => e.key === 'Enter' && ajouterTodo()}
      />
      <button onClick={ajouterTodo}>Ajouter</button>
      
      <ul>
        {todos.map(todo => (
          <li key={todo.id}>
            {todo.texte}
            <button onClick={() => supprimerTodo(todo.id)}>X</button>
          </li>
        ))}
      </ul>
    </div>
  )
}
```

### Exercice 5: Formulaire Contrôlé

```javascript
// TODO: Créer un formulaire d'inscription
function FormulaireInscription() {
  const [form, setForm] = useState({
    nom: '',
    email: '',
    age: '',
    accepte: false
  })
  
  const handleChange = (e) => {
    const { name, value, type, checked } = e.target
    setForm({
      ...form,
      [name]: type === 'checkbox' ? checked : value
    })
  }
  
  const handleSubmit = (e) => {
    e.preventDefault()
    console.log('Inscription:', form)
  }
  
  return (
    <form onSubmit={handleSubmit}>
      <input
        name="nom"
        value={form.nom}
        onChange={handleChange}
        placeholder="Nom"
      />
      
      <input
        name="email"
        type="email"
        value={form.email}
        onChange={handleChange}
        placeholder="Email"
      />
      
      <input
        name="age"
        type="number"
        value={form.age}
        onChange={handleChange}
        placeholder="Âge"
      />
      
      <label>
        <input
          name="accepte"
          type="checkbox"
          checked={form.accepte}
          onChange={handleChange}
        />
        J'accepte les conditions
      </label>
      
      <button type="submit" disabled={!form.accepte}>
        S'inscrire
      </button>
    </form>
  )
}
```

---

## 6.3 Exercices Zustand

### Exercice 6: Store de Panier

```javascript
// TODO: Créer un store pour un panier d'achats
import { create } from 'zustand'

export const useCartStore = create((set, get) => ({
  items: [],
  
  addItem: (product) => set((state) => {
    const existing = state.items.find(item => item.id === product.id)
    
    if (existing) {
      return {
        items: state.items.map(item =>
          item.id === product.id
            ? { ...item, quantity: item.quantity + 1 }
            : item
        )
      }
    }
    
    return {
      items: [...state.items, { ...product, quantity: 1 }]
    }
  }),
  
  removeItem: (productId) => set((state) => ({
    items: state.items.filter(item => item.id !== productId)
  })),
  
  updateQuantity: (productId, quantity) => set((state) => ({
    items: state.items.map(item =>
      item.id === productId ? { ...item, quantity } : item
    )
  })),
  
  getTotal: () => {
    const items = get().items
    return items.reduce((total, item) => 
      total + (item.price * item.quantity), 0
    )
  },
  
  clearCart: () => set({ items: [] })
}))
```

---

## 6.4 Exercices jQuery

### Exercice 7: Menu Déroulant

```javascript
// TODO: Créer un menu déroulant animé
$(document).ready(function() {
  // Cacher tous les sous-menus
  $('.submenu').hide()
  
  // Toggle au clic
  $('.menu-item').click(function() {
    $(this).find('.submenu').slideToggle(300)
    $(this).toggleClass('active')
  })
  
  // Fermer les autres au clic
  $('.menu-item').click(function() {
    $('.menu-item').not(this).find('.submenu').slideUp(300)
    $('.menu-item').not(this).removeClass('active')
  })
})
```

### Exercice 8: Validation de Formulaire

```javascript
// TODO: Valider un formulaire avec jQuery
$(document).ready(function() {
  $('#formulaire').submit(function(e) {
    e.preventDefault()
    
    let valide = true
    
    // Valider le nom
    const nom = $('#nom').val()
    if (nom.length < 3) {
      $('#nom').addClass('error')
      valide = false
    } else {
      $('#nom').removeClass('error')
    }
    
    // Valider l'email
    const email = $('#email').val()
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
    if (!emailRegex.test(email)) {
      $('#email').addClass('error')
      valide = false
    } else {
      $('#email').removeClass('error')
    }
    
    if (valide) {
      console.log('Formulaire valide!')
      this.submit()
    }
  })
})
```

---

## 6.5 Projet Mini-Planning

### TODO: Créer un mini-planning simplifié

```javascript
// Store
const usePlanningStore = create((set, get) => ({
  events: [],
  
  addEvent: (event) => set((state) => ({
    events: [...state.events, { ...event, id: Date.now() }]
  })),
  
  deleteEvent: (id) => set((state) => ({
    events: state.events.filter(e => e.id !== id)
  })),
  
  getEventsByDay: (day) => {
    return get().events.filter(e => e.day === day)
  }
}))

// Composant
function MiniPlanning() {
  const { events, addEvent, deleteEvent, getEventsByDay } = usePlanningStore()
  const days = ['Lundi', 'Mardi', 'Mercredi', 'Jeudi', 'Vendredi']
  
  return (
    <div className="planning">
      {days.map(day => (
        <div key={day} className="day-column">
          <h3>{day}</h3>
          {getEventsByDay(day).map(event => (
            <div key={event.id} className="event">
              <p>{event.title}</p>
              <button onClick={() => deleteEvent(event.id)}>X</button>
            </div>
          ))}
        </div>
      ))}
    </div>
  )
}
```

---

🎉 **Félicitations!** Vous avez maintenant toutes les bases pour comprendre et modifier le projet de planning!
