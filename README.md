# 📞 NumberBook — Android + PHP + MySQL (Contacts Sync App)
Application complète de gestion et synchronisation de contacts entre un appareil Android et un serveur distant PHP/MySQL.
---
## 🚀 Objectif du projet
Créer une application permettant de :
- Lire les contacts du téléphone
- Les afficher dans une liste Android
- Les synchroniser vers un serveur distant
- Rechercher des contacts depuis le serveur
- Stocker les contacts dans une base MySQL
---
## 🧱 Architecture globale

Android App
↓ (Retrofit)
PHP REST API
↓
MySQL Database

---
## 🗄️ Partie 1 — Base de données MySQL
### 📌 Création de la base
sql
CREATE DATABASE IF NOT EXISTS numberbook
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;
USE numberbook;

⸻

📌 Table contact

CREATE TABLE contact (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    phone VARCHAR(50) NOT NULL,
    source VARCHAR(50) DEFAULT 'mobile',
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

⸻

⚙️ Partie 2 — Backend PHP (API REST)

📁 Structure du projet

numberbook-api/
│
├── config/
├── model/
├── service/
└── api/
 id="php_structure"
---
### 🔌 Connexion DB (PDO)
- Classe Database.php
- Utilise PDO + UTF-8
- Gestion des erreurs via exceptions
---
### 📦 Model
```php
class Contact {
    public $id;
    public $name;
    public $phone;
    public $source;
    public $created_at;
}

⸻

🧠 Service (logique métier)

Fonctions principales :

* insert(name, phone, source)
* getAll()
* search(keyword)

✔️ Utilise requêtes préparées
✔️ Sécurisé contre injection SQL
✔️ Retourne des données JSON-ready

⸻

🌐 API endpoints

➕ Ajouter contact

POST /insertContact.php

📥 Liste des contacts

GET /getAllContacts.php

🔍 Recherche

GET /searchContact.php?keyword=ali

⸻

📱 Partie 3 — Application Android

📌 Permissions

<uses-permission android:name="android.permission.READ_CONTACTS" />
<uses-permission android:name="android.permission.INTERNET" />

⸻

📦 Dépendances

implementation 'com.squareup.retrofit2:retrofit:2.11.0'
implementation 'com.squareup.retrofit2:converter-gson:2.11.0'
implementation 'androidx.recyclerview:recyclerview:1.3.2'
implementation 'com.google.android.material:material:1.11.0'

⸻

📊 Interface utilisateur

Éléments UI

* Charger contacts
* Synchroniser vers serveur
* Recherche
* RecyclerView pour affichage

⸻

📡 Modèles Android

Contact.java

Représente un contact mobile + serveur :

* id
* name
* phone
* source
* created_at

⸻

ApiResponse.java

Réponse serveur :

{
  "success": true,
  "message": "Contact inséré avec succès"
}

⸻

🔗 API Retrofit

Interface ContactApi

@POST("insertContact.php")
Call<ApiResponse> insertContact(@Body Contact contact);
@GET("getAllContacts.php")
Call<List<Contact>> getAllContacts();
@GET("searchContact.php")
Call<List<Contact>> searchContacts(@Query("keyword") String keyword);

⸻

Retrofit Client

* Singleton Retrofit
* Base URL :

http://192.168.1.10/numberbook-api/api/

⸻

📋 RecyclerView

Fonctionnalités

* Affichage des contacts
* Mise à jour dynamique
* Optimisation performance

⸻

📱 MainActivity — Fonctionnement

🔹 Charger contacts

* Accès aux contacts du téléphone
* Utilisation ContentResolver
* Gestion permission runtime

⸻

🔹 Synchronisation serveur

* Parcourt la liste locale
* Envoie chaque contact via Retrofit
* Requêtes asynchrones (enqueue)

⸻

🔹 Recherche

* Envoie keyword au serveur
* Affiche résultats filtrés

⸻

🔄 Flux global

➕ Synchronisation

Contacts Android → Retrofit → PHP API → MySQL

⸻

📥 Lecture

MySQL → PHP API → Retrofit → Android RecyclerView

⸻

🧪 Tests à effectuer

✔️ Test 1 — Chargement contacts

* Permission demandée
* Contacts affichés

✔️ Test 2 — Sync serveur

* Contacts insérés dans MySQL

✔️ Test 3 — Recherche

* Résultats filtrés

✔️ Test 4 — API directe

* Test via navigateur / Postman
