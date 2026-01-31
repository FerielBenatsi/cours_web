# 📚 Cours Complet JavaScript, React et jQuery

## Table des Matières

1. [JavaScript Moderne (ES6+)](#javascript-moderne)
2. [React Fondamentaux](#react-fondamentaux)
3. [jQuery Essentiels](#jquery-essentiels)
4. [Concepts Avancés du Projet](#concepts-avancés)
5. [Exercices Pratiques](#exercices-pratiques)

---

# 1. JavaScript Moderne (ES6+) {#javascript-moderne}

## 1.1 Les Variables (let, const, var)

### Différences et Utilisation

```javascript
// VAR (ancienne méthode - à éviter)
var nom = "Alice"
var nom = "Bob"  // ❌ Redéclaration possible (problème!)
console.log(nom) // "Bob"

// LET (variable modifiable)
let age = 25
age = 26  // ✅ Modification OK
// let age = 27  // ❌ Erreur: redéclaration interdite
console.log(age) // 26

// CONST (constante - non modifiable)
const PI = 3.14159
// PI = 3.14  // ❌ Erreur: modification interdite
console.log(PI) // 3.14159

// Attention avec les objets et tableaux
const user = { name: "Alice" }
user.name = "Bob"  // ✅ OK: on modifie la propriété, pas la référence
user = { name: "Charlie" }  // ❌ Erreur: on ne peut pas réassigner

const fruits = ["pomme", "banane"]
fruits.push("orange")  // ✅ OK: on modifie le contenu
fruits = []  // ❌ Erreur: on ne peut pas réassigner
```

### Portée (Scope)

```javascript
// Portée de bloc avec let/const
if (true) {
  let x = 10
  const y = 20
  var z = 30
  console.log(x, y, z) // 10, 20, 30
}

// console.log(x)  // ❌ Erreur: x n'existe pas ici
// console.log(y)  // ❌ Erreur: y n'existe pas ici
console.log(z)  // ✅ 30 (var ignore les blocs!)

// Règle: Toujours utiliser const par défaut, let si nécessaire, jamais var
```

---

## 1.2 Les Fonctions

### Fonctions Traditionnelles

```javascript
// Déclaration de fonction
function addition(a, b) {
  return a + b
}

console.log(addition(5, 3)) // 8

// Expression de fonction
const multiplication = function(a, b) {
  return a * b
}

console.log(multiplication(4, 5)) // 20
```

### Fonctions Flèches (Arrow Functions)

```javascript
// Syntaxe courte
const carre = (x) => x * x
console.log(carre(5)) // 25

// Équivalent avec accolades
const carreVerbose = (x) => {
  return x * x
}

// Plusieurs paramètres
const somme = (a, b) => a + b

// Pas de paramètre
const bonjour = () => console.log("Bonjour!")

// Un seul paramètre (parenthèses optionnelles)
const double = x => x * 2

// Retour d'objet (attention aux accolades!)
const creerUser = (nom, age) => ({ nom, age })
// Équivalent à: { nom: nom, age: age }

console.log(creerUser("Alice", 25)) // { nom: "Alice", age: 25 }
```

### Différence Importante : `this`

```javascript
// Fonction traditionnelle
const obj1 = {
  nom: "Objet 1",
  methode: function() {
    console.log(this.nom)  // "Objet 1"
  }
}

// Fonction flèche (hérite du this parent)
const obj2 = {
  nom: "Objet 2",
  methode: () => {
    console.log(this.nom)  // undefined (this = window ou global)
  }
}

// Cas pratique dans React
class Composant {
  constructor() {
    this.etat = "actif"
    
    // Fonction traditionnelle - perd le this
    this.mauvaisHandler = function() {
      console.log(this.etat)  // ❌ undefined
    }
    
    // Fonction flèche - garde le this
    this.bonHandler = () => {
      console.log(this.etat)  // ✅ "actif"
    }
  }
}
```

---

## 1.3 Tableaux et Méthodes

### Création et Accès

```javascript
const fruits = ["pomme", "banane", "orange"]

console.log(fruits[0])     // "pomme" (index 0)
console.log(fruits.length) // 3

// Ajout
fruits.push("kiwi")        // Ajoute à la fin
fruits.unshift("fraise")   // Ajoute au début

// Suppression
fruits.pop()               // Retire le dernier
fruits.shift()             // Retire le premier

// Modification
fruits[1] = "mangue"
```

### Méthodes Essentielles (très utilisées en React)

#### map() - Transformer chaque élément

```javascript
const nombres = [1, 2, 3, 4, 5]

// Multiplier par 2
const doubles = nombres.map(n => n * 2)
console.log(doubles) // [2, 4, 6, 8, 10]

// Créer des objets
const users = ["Alice", "Bob", "Charlie"]
const usersObj = users.map(nom => ({ nom, actif: true }))
console.log(usersObj)
// [
//   { nom: "Alice", actif: true },
//   { nom: "Bob", actif: true },
//   { nom: "Charlie", actif: true }
// ]

// ⭐ Utilisation en React (très fréquent!)
const prenoms = ["Alice", "Bob", "Charlie"]
const listeHTML = prenoms.map(prenom => (
  <li key={prenom}>{prenom}</li>
))
```

#### filter() - Filtrer les éléments

```javascript
const nombres = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

// Nombres pairs
const pairs = nombres.filter(n => n % 2 === 0)
console.log(pairs) // [2, 4, 6, 8, 10]

// Nombres > 5
const grands = nombres.filter(n => n > 5)
console.log(grands) // [6, 7, 8, 9, 10]

// ⭐ Exemple du projet: Filtrer les créneaux
const slots = [
  { id: 1, unitId: 'ia-ml', specialtyId: 'ia' },
  { id: 2, unitId: 'gl-arch', specialtyId: 'gl' },
  { id: 3, unitId: 'ia-dl', specialtyId: 'ia' }
]

const slotsIA = slots.filter(slot => slot.specialtyId === 'ia')
console.log(slotsIA)
// [
//   { id: 1, unitId: 'ia-ml', specialtyId: 'ia' },
//   { id: 3, unitId: 'ia-dl', specialtyId: 'ia' }
// ]
```

#### find() - Trouver un élément

```javascript
const users = [
  { id: 1, nom: "Alice" },
  { id: 2, nom: "Bob" },
  { id: 3, nom: "Charlie" }
]

// Trouver Bob
const bob = users.find(user => user.id === 2)
console.log(bob) // { id: 2, nom: "Bob" }

// Si non trouvé
const inexistant = users.find(user => user.id === 999)
console.log(inexistant) // undefined

// ⭐ Exemple du projet
const specialty = SPECIALTIES.find(s => s.id === 'ia')
```

#### reduce() - Réduire à une valeur

```javascript
const nombres = [1, 2, 3, 4, 5]

// Somme
const somme = nombres.reduce((acc, n) => acc + n, 0)
console.log(somme) // 15

// Explication:
// Itération 1: acc=0, n=1  → retour: 0+1=1
// Itération 2: acc=1, n=2  → retour: 1+2=3
// Itération 3: acc=3, n=3  → retour: 3+3=6
// Itération 4: acc=6, n=4  → retour: 6+4=10
// Itération 5: acc=10, n=5 → retour: 10+5=15

// Compter les occurrences
const fruits = ["pomme", "banane", "pomme", "orange", "banane", "pomme"]
const compteur = fruits.reduce((acc, fruit) => {
  acc[fruit] = (acc[fruit] || 0) + 1
  return acc
}, {})
console.log(compteur)
// { pomme: 3, banane: 2, orange: 1 }
```

#### forEach() - Boucle sur chaque élément

```javascript
const fruits = ["pomme", "banane", "orange"]

// Afficher chaque fruit
fruits.forEach(fruit => {
  console.log(fruit)
})
// pomme
// banane
// orange

// Avec index
fruits.forEach((fruit, index) => {
  console.log(`${index}: ${fruit}`)
})
// 0: pomme
// 1: banane
// 2: orange
```

#### Chaînage de Méthodes

```javascript
const nombres = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

// Filtrer les pairs, les multiplier par 2, puis sommer
const resultat = nombres
  .filter(n => n % 2 === 0)  // [2, 4, 6, 8, 10]
  .map(n => n * 2)           // [4, 8, 12, 16, 20]
  .reduce((a, b) => a + b)   // 60

console.log(resultat) // 60
```

---

## 1.4 Objets

### Création et Accès

```javascript
// Création d'objet
const user = {
  nom: "Alice",
  age: 25,
  email: "alice@example.com",
  actif: true
}

// Accès aux propriétés
console.log(user.nom)      // "Alice"
console.log(user["age"])   // 25

// Modification
user.age = 26
user.ville = "Paris"       // Ajouter une propriété

// Suppression
delete user.email
```

### Destructuration (Destructuring)

```javascript
const user = {
  nom: "Alice",
  age: 25,
  ville: "Paris"
}

// Ancienne méthode
const nom = user.nom
const age = user.age

// Nouvelle méthode (destructuration)
const { nom, age } = user
console.log(nom, age) // "Alice", 25

// Avec renommage
const { nom: prenom, age: annees } = user
console.log(prenom, annees) // "Alice", 25

// Avec valeur par défaut
const { nom, pays = "France" } = user
console.log(pays) // "France"

// ⭐ Très utilisé en React pour les props
function Composant({ nom, age }) {
  return <div>{nom} a {age} ans</div>
}

// Équivalent à:
function Composant(props) {
  return <div>{props.nom} a {props.age} ans</div>
}
```

### Spread Operator (...)

```javascript
const user = {
  nom: "Alice",
  age: 25
}

// Copier un objet
const userCopy = { ...user }

// Ajouter des propriétés
const userComplet = {
  ...user,
  ville: "Paris",
  pays: "France"
}

// Modifier une propriété
const userModifie = {
  ...user,
  age: 26  // Écrase la valeur existante
}

console.log(userModifie)
// { nom: "Alice", age: 26 }

// ⭐ Très utilisé en React pour l'état
const [state, setState] = useState({ nom: "Alice", age: 25 })

// Modifier l'âge sans perdre le nom
setState({ ...state, age: 26 })
```

### Méthodes d'Objet

```javascript
const user = {
  nom: "Alice",
  age: 25,
  ville: "Paris"
}

// Object.keys() - Obtenir les clés
console.log(Object.keys(user))
// ["nom", "age", "ville"]

// Object.values() - Obtenir les valeurs
console.log(Object.values(user))
// ["Alice", 25, "Paris"]

// Object.entries() - Obtenir les paires clé-valeur
console.log(Object.entries(user))
// [["nom", "Alice"], ["age", 25], ["ville", "Paris"]]

// Itérer sur un objet
Object.entries(user).forEach(([cle, valeur]) => {
  console.log(`${cle}: ${valeur}`)
})
// nom: Alice
// age: 25
// ville: Paris
```

---

## 1.5 Template Literals (Chaînes de Caractères)

```javascript
const nom = "Alice"
const age = 25

// Ancienne méthode (concaténation)
const message1 = "Bonjour, je m'appelle " + nom + " et j'ai " + age + " ans"

// Nouvelle méthode (template literals)
const message2 = `Bonjour, je m'appelle ${nom} et j'ai ${age} ans`

// Multi-lignes
const texte = `
  Première ligne
  Deuxième ligne
  Troisième ligne
`

// Expressions
const total = `Le total est: ${10 + 20}`  // "Le total est: 30"

// ⭐ Exemple du projet
const filename = `planning_m1_${selectedSpecialty}_${selectedGroup}_${selectedSemester}.csv`
```

---

## 1.6 Conditions et Opérateurs

### If / Else

```javascript
const age = 18

if (age >= 18) {
  console.log("Majeur")
} else {
  console.log("Mineur")
}

// If / Else If / Else
const note = 85

if (note >= 90) {
  console.log("Excellent")
} else if (note >= 70) {
  console.log("Bien")
} else if (note >= 50) {
  console.log("Passable")
} else {
  console.log("Échec")
}
```

### Opérateur Ternaire

```javascript
const age = 20
const statut = age >= 18 ? "Majeur" : "Mineur"

// Équivalent à:
let statut2
if (age >= 18) {
  statut2 = "Majeur"
} else {
  statut2 = "Mineur"
}

// ⭐ Très utilisé en React (JSX)
function Composant({ age }) {
  return (
    <div>
      {age >= 18 ? <p>Majeur</p> : <p>Mineur</p>}
    </div>
  )
}
```

### Opérateurs Logiques

```javascript
// && (ET) - Les deux conditions doivent être vraies
const age = 20
const permis = true

if (age >= 18 && permis) {
  console.log("Peut conduire")
}

// || (OU) - Au moins une condition doit être vraie
const estAdmin = false
const estModo = true

if (estAdmin || estModo) {
  console.log("Accès autorisé")
}

// ! (NON) - Inverse la condition
const estConnecte = false

if (!estConnecte) {
  console.log("Veuillez vous connecter")
}

// ⭐ Court-circuit (short-circuit)
// && retourne la première valeur falsy ou la dernière
const user = { nom: "Alice" }
const nom = user && user.nom  // "Alice"

// || retourne la première valeur truthy ou la dernière
const prenom = null || undefined || "Anonyme"  // "Anonyme"

// ⭐ Très utilisé en React
function Composant({ user }) {
  return (
    <div>
      {user && <p>Bonjour {user.nom}</p>}
      {/* Affiche le paragraphe seulement si user existe */}
    </div>
  )
}
```

### Nullish Coalescing (??)

```javascript
// Différence entre || et ??
const valeur1 = 0 || 100    // 100 (0 est falsy)
const valeur2 = 0 ?? 100    // 0 (0 n'est ni null ni undefined)

const valeur3 = "" || "défaut"   // "défaut" ("" est falsy)
const valeur4 = "" ?? "défaut"   // "" ("" n'est ni null ni undefined)

// Utile pour les valeurs par défaut
const config = {
  timeout: 0,
  retries: null
}

const timeout = config.timeout ?? 5000  // 0 (pas 5000!)
const retries = config.retries ?? 3     // 3 (null remplacé)
```

---

## 1.7 Boucles

### for

```javascript
// Boucle classique
for (let i = 0; i < 5; i++) {
  console.log(i)
}
// 0, 1, 2, 3, 4

// Parcourir un tableau
const fruits = ["pomme", "banane", "orange"]
for (let i = 0; i < fruits.length; i++) {
  console.log(fruits[i])
}
```

### for...of (tableaux)

```javascript
const fruits = ["pomme", "banane", "orange"]

for (const fruit of fruits) {
  console.log(fruit)
}
// pomme
// banane
// orange
```

### for...in (objets)

```javascript
const user = { nom: "Alice", age: 25, ville: "Paris" }

for (const cle in user) {
  console.log(`${cle}: ${user[cle]}`)
}
// nom: Alice
// age: 25
// ville: Paris
```

### while

```javascript
let i = 0
while (i < 5) {
  console.log(i)
  i++
}
// 0, 1, 2, 3, 4
```

---

## 1.8 Imports et Exports (Modules)

### Export

```javascript
// data.js
export const PI = 3.14159

export function addition(a, b) {
  return a + b
}

export const multiplication = (a, b) => a * b

// Export par défaut (un seul par fichier)
export default class Calculator {
  add(a, b) { return a + b }
}

// Ou tout exporter à la fin
const PI = 3.14159
function addition(a, b) { return a + b }

export { PI, addition }
```

### Import

```javascript
// Importer des exports nommés
import { PI, addition } from './data.js'

// Importer tout
import * as Math from './data.js'
console.log(Math.PI)
console.log(Math.addition(5, 3))

// Importer l'export par défaut
import Calculator from './data.js'

// Combiner
import Calculator, { PI, addition } from './data.js'

// Renommer
import { addition as add } from './data.js'

// ⭐ Exemples du projet
import { useScheduleStore } from '../lib/scheduleStore'
import { DAYS, TIME_SLOTS } from '../lib/types'
import { Header } from './components/Header'
```

---

## 1.9 Promesses et Async/Await

### Promesses

```javascript
// Créer une promesse
const promesse = new Promise((resolve, reject) => {
  const succes = true
  
  if (succes) {
    resolve("Opération réussie!")
  } else {
    reject("Erreur!")
  }
})

// Utiliser une promesse
promesse
  .then(resultat => console.log(resultat))
  .catch(erreur => console.error(erreur))
```

### Async/Await

```javascript
// Fonction asynchrone
async function chargerDonnees() {
  try {
    const response = await fetch('https://api.example.com/data')
    const data = await response.json()
    return data
  } catch (erreur) {
    console.error("Erreur:", erreur)
  }
}

// Utilisation
chargerDonnees().then(data => console.log(data))

// Ou dans une autre fonction async
async function main() {
  const data = await chargerDonnees()
  console.log(data)
}
```

---

Continuons avec la partie 2...
