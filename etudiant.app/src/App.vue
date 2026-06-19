<script setup>
import { ref, computed } from 'vue'

const etudiants = ref([
  { id: 1, nom: 'Gilles', age: 22, filiere: 'Informatique' },
  { id: 2, nom: 'Paul', age: 20, filiere: 'Réseau' },
  { id: 3, nom: 'Marie', age: 21, filiere: 'Informatique' }
])

// Champs du formulaire pour ajouter un étudiant
const nouveauNom = ref('')
const nouvelAge = ref('')
const nouvelleFiliere = ref('')

// Champ de recherche
const recherche = ref('')

// --- Gestion de la modification ---
const editingId = ref(null) // id de l'étudiant en cours d'édition (null = aucun)
const editNom = ref('')
const editAge = ref('')
const editFiliere = ref('')

// Ajouter un étudiant
function ajouterEtudiant() {
  // On vérifie que les champs ne sont pas vides
  if (!nouveauNom.value || !nouvelAge.value || !nouvelleFiliere.value) {
    alert('Remplis tous les champs !')
    return
  }

  etudiants.value.push({
    id: Date.now(), // identifiant unique basé sur l'heure actuelle
    nom: nouveauNom.value,
    age: nouvelAge.value,
    filiere: nouvelleFiliere.value
  })

  // On vide le formulaire après ajout
  nouveauNom.value = ''
  nouvelAge.value = ''
  nouvelleFiliere.value = ''
}

// Supprimer un étudiant par son id
function supprimerEtudiant(id) {
  etudiants.value = etudiants.value.filter(etudiant => etudiant.id !== id)
}

// Passer une ligne en mode édition et pré-remplir les champs
function modifierEtudiant(etudiant) {
  editingId.value = etudiant.id
  editNom.value = etudiant.nom
  editAge.value = etudiant.age
  editFiliere.value = etudiant.filiere
}

// Enregistrer les modifications faites sur un étudiant
function enregistrerModification(id) {
  if (!editNom.value || !editAge.value || !editFiliere.value) {
    alert('Remplis tous les champs !')
    return
  }

  const etudiant = etudiants.value.find(e => e.id === id)
  if (etudiant) {
    etudiant.nom = editNom.value
    etudiant.age = editAge.value
    etudiant.filiere = editFiliere.value
  }

  editingId.value = null
}

// Annuler la modification en cours
function annulerModification() {
  editingId.value = null
}

// Liste filtrée selon la recherche (computed = recalculé automatiquement)
const etudiantsFiltres = computed(() => {
  return etudiants.value.filter(etudiant =>
    etudiant.nom.toLowerCase().includes(recherche.value.toLowerCase())
  )
})

// Nombre total d'étudiants
const totalEtudiants = computed(() => etudiants.value.length)
</script>

<template>
  <div class="container">
    <h1>Gestion des étudiants</h1>
    <p class="compteur">{{ totalEtudiants }} étudiant(s) inscrit(s)</p>

    <!-- Formulaire d'ajout -->
    <div class="formulaire">
      <input v-model="nouveauNom" placeholder="Nom" />
      <input v-model="nouvelAge" type="number" placeholder="Âge" />
      <input v-model="nouvelleFiliere" placeholder="Filière" />
      <button @click="ajouterEtudiant">+ Ajouter</button>
    </div>

    <!-- Barre de recherche -->
    <div class="recherche-wrapper">
      <input
        v-model="recherche"
        class="recherche"
        placeholder="🔍 Rechercher un étudiant..."
      />
      <button v-if="recherche" class="effacer" @click="recherche = ''">Effacer la recherche</button>
    </div>

    <table>
      <tr>
        <th>Nom</th>
        <th>Âge</th>
        <th>Filière</th>
        <th>Action</th>
      </tr>

      <tr v-for="etudiant in etudiantsFiltres" :key="etudiant.id">
        <!-- Ligne en mode édition -->
        <template v-if="editingId === etudiant.id">
          <td><input v-model="editNom" class="edit-input" /></td>
          <td><input v-model="editAge" type="number" class="edit-input" /></td>
          <td><input v-model="editFiliere" class="edit-input" /></td>
          <td>
            <button class="enregistrer" @click="enregistrerModification(etudiant.id)">Enregistrer</button>
            <button class="annuler" @click="annulerModification">Annuler</button>
          </td>
        </template>

        <!-- Ligne en mode affichage normal -->
        <template v-else>
          <td>{{ etudiant.nom }}</td>
          <td>{{ etudiant.age }}</td>
          <td>{{ etudiant.filiere }}</td>
          <td>
            <button class="modifier" @click="modifierEtudiant(etudiant)">Modifier</button>
            <button class="supprimer" @click="supprimerEtudiant(etudiant.id)">Supprimer</button>
          </td>
        </template>
      </tr>

      <!-- Message si aucun résultat -->
      <tr v-if="etudiantsFiltres.length === 0">
        <td colspan="4" class="vide">Aucun étudiant trouvé</td>
      </tr>
    </table>
  </div>
</template>

<style>
.container {
  width: 800px;
  margin: 50px auto;
  font-family: Arial, sans-serif;
  color: #333;
}
h1 {
  text-align: center;
  color: #42b883;
  margin-bottom: 4px;
}
.compteur {
  text-align: center;
  color: #888;
  margin-bottom: 20px;
}
.formulaire {
  display: flex;
  gap: 8px;
  margin-bottom: 16px;
}
.formulaire input {
  flex: 1;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 6px;
}
.formulaire button {
  background: #42b883;
  color: white;
  border: none;
  padding: 10px 16px;
  border-radius: 6px;
  cursor: pointer;
  white-space: nowrap;
}
.formulaire button:hover {
  background: #369870;
}
.recherche-wrapper {
  display: flex;
  gap: 8px;
  margin-bottom: 16px;
}
.recherche {
  flex: 1;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 6px;
  box-sizing: border-box;
}
.effacer {
  background: #888;
  color: white;
  border: none;
  padding: 0 14px;
  border-radius: 6px;
  cursor: pointer;
  white-space: nowrap;
}
.effacer:hover {
  background: #666;
}
table {
  width: 100%;
  border-collapse: collapse;
  background: white;
  box-shadow: 0 0 10px rgba(0,0,0,0.1);
}
th {
  background: #42b883;
  color: white;
  padding: 12px;
}
td {
  padding: 12px;
  text-align: center;
  border-bottom: 1px solid #ddd;
  color: #333;
}
tr:hover {
  background: #f5f5f5;
}
.supprimer {
  background: #e57373;
  color: white;
  border: none;
  padding: 6px 10px;
  border-radius: 4px;
  cursor: pointer;
}
.supprimer:hover {
  background: #c94f4f;
}
.modifier {
  background: #5b9bd5;
  color: white;
  border: none;
  padding: 6px 10px;
  border-radius: 4px;
  cursor: pointer;
  margin-right: 4px;
}
.modifier:hover {
  background: #3f7eb8;
}
.enregistrer {
  background: #42b883;
  color: white;
  border: none;
  padding: 6px 10px;
  border-radius: 4px;
  cursor: pointer;
  margin-right: 4px;
}
.enregistrer:hover {
  background: #369870;
}
.annuler {
  background: #aaa;
  color: white;
  border: none;
  padding: 6px 10px;
  border-radius: 4px;
  cursor: pointer;
}
.annuler:hover {
  background: #888;
}
.edit-input {
  width: 100%;
  padding: 6px;
  border: 1px solid #42b883;
  border-radius: 4px;
  box-sizing: border-box;
}
.vide {
  color: #aaa;
  font-style: italic;
}
</style>