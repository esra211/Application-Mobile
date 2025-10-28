# 🏥 Tibibi – Votre Compagnon Santé au Quotidien

**Tibibi** est une application mobile Android conçue pour faciliter la recherche et la prise de rendez-vous médicaux en Tunisie. Elle met en relation les patients avec les médecins de manière simple et rapide, tout en offrant une plateforme aux professionnels de santé pour gérer leurs consultations.

## 🎯 Fonctionnalités Principales
### 👨‍⚕️ Pour les Patients
- 🔍 Recherche de médecins par **spécialité** (Cardiologie, Dermatologie, Dentiste, Gastroentérologie, etc.)  
- 📍 **Géolocalisation** des médecins à proximité  
- 🗺️ **Carte interactive** affichant l’emplacement des professionnels disponibles  
- 🗓️ **Réservation en ligne** avec sélection du créneau horaire  
- 🏠 Détails complets sur chaque médecin (adresse, paiement, contact)  
- 🔐 **Authentification sécurisée** (email/mot de passe ou Google Sign-In)

### 🩺 Pour les Médecins
- 📝 **Inscription professionnelle** avec profil détaillé  
- ⚙️ Gestion des informations (spécialité, adresse, modes de paiement)  
- 📢 **Visibilité optimisée** pour attirer de nouveaux patients  

## 🛠️ Technologies Utilisées

| Catégorie | Technologie |
|------------|--------------|
| **Langage** | Kotlin |
| **Architecture** | MVVM (Model-View-ViewModel) |
| **Base de données** | Firebase Firestore |
| **Authentification** | Firebase Authentication + Google Sign-In |
| **Cartographie** | Google Maps API |
| **Géolocalisation** | Google Play Services Location |
| **IDE** | Android Studio |

## 📱 Interfaces Principales

- **MainActivity** → Écran d’accueil  
- **HomeActivity** → Choix entre inscription et connexion  
- **InscriptionActivity** → Formulaire d’inscription utilisateur  
- **ConnexionActivity** → Connexion via Email/Google  
- **ChoixActivity** → Sélection du profil (Médecin / Patient)  
- **MedecinActivity** → Gestion des informations du médecin  
- **PatientActivity** → Recherche de médecins  
- **MapsActivity** → Carte interactive des médecins  
- **BookingActivity** → Réservation de rendez-vous

## 🔐 Sécurité
  
  - Authentification sécurisée via Firebase Auth
  - Validation des données côté client
  - Gestion des permissions Android (localisation, Internet, etc.)
  
