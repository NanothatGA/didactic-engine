# 🎓 Didactique Engine

> **Moteur modulaire d'apprentissage interactif, de génération de contenu pédagogique et d'évaluation adaptative propulsé par l'IA.**  
> *Développé par **G-A Globale Innovation***

![Version](https://img.shields.io/badge/version-1.0.0-0ea5e9)
![License](https://img.shields.io/badge/license-MIT-eab308)
![Stack](https://img.shields.io/badge/stack-Python%20%7C%20Node.js%20%7C%20React-1e293b)

---

## 📋 À propos du projet

**Didactique Engine** est un moteur logiciel conçu pour transformer des données techniques brutes, des protocoles opérationnels ou des concepts complexes en parcours d'apprentissage structurés et interactifs. 

Pensé pour s'adapter au rythme et au niveau de chaque utilisateur, il combine des algorithmes de progression pédagogique avec l'intelligence artificielle générative pour automatiser la création d'exercices, de simulations et de rétroactions ciblées.

### Fonctionnalités principales
* **Génération dynamique de modules :** Conversion automatique de documentation technique en leçons séquentielles.
* **Évaluation adaptative :** Ajustement de la difficulté des questions et scénarios en fonction des réponses de l'apprenant.
* **Architecture modulaire :** Intégration facile via API REST ou webhooks dans des applications web, mobiles ou des environnements IoT éducatifs.
* **Suivi analytique :** Mesure de la rétention, des taux de réussite et des lacunes par thématique.

---

## 🛠️ Stack Technique

* **Backend / Core Engine :** Python / Node.js (Express)
* **Frontend / Interface :** React & HTML5/CSS3
* **Base de données & Temps réel :** Firebase Realtime Database
* **Intégration IA :** Google AI Studio / Modèles LLM
* **Déploiement & CI/CD :** Docker, Nginx, GitHub Actions

---

## 🚀 Installation et démarrage rapide

### Prérequis
* **Python 3.10+** ou **Node.js 18+**
* **Git**
* Une clé API valide (ex. Google AI Studio)

### 1. Cloner le dépôt
```bash
git clone [https://github.com/NanothatGA/didactique-engine.git](https://github.com/NanothatGA/didactique-engine.git)
cd didactique-engine
2. Configurer l'environnement
Crée un environnement virtuel et installe les dépendances :

PowerShell
# Sous Windows (PowerShell)
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
3. Variables d'environnement
Copie le fichier d'exemple et renseigne tes propres clés :

PowerShell
Copy-Item .env.example .env
Exemple de contenu pour .env :

Extrait de code
PORT=3000
AI_API_KEY=votre_cle_api_ici
FIREBASE_DB_URL=[https://votre-projet.firebaseio.com](https://votre-projet.firebaseio.com)
NODE_ENV=development
4. Lancer le moteur
PowerShell
python main.py
# Ou pour le serveur API :
npm start
📂 Structure du projet
Plaintext
didactique-engine/
├── src/
│   ├── core/           # Logique de progression et moteur de règles pédagogiques
│   ├── api/            # Routes Express / Endpoints REST
│   ├── ai/             # Connecteurs et prompts structurés pour l'IA
│   └── utils/          # Outils de validation et formatage
├── tests/              # Tests unitaires et d'intégration (Jest / Pytest)
├── .github/workflows/  # Pipelines CI/CD GitHub Actions
├── Dockerfile          # Configuration de conteneurisation
├── .env.example        # Modèle de variables d'environnement
└── README.md           # Documentation du projet
🤝 Contribution
Les contributions, rapports de bogues et suggestions d'amélioration sont les bienvenus :

Fork le projet

Crée ta branche de fonctionnalité (git checkout -b feature/NouvelleFonctionnalite)

Commit tes changements (git commit -m "Ajout d'une nouvelle fonctionnalité")

Push vers la branche (git push origin feature/NouvelleFonctionnalite)

Ouvre une Pull Request

📄 Licence et Contact
Distribué sous licence MIT. Voir le fichier LICENSE pour plus d'informations.

Gilles-Arnaud Marceau — Fondateur, G-A Globale Innovation

GitHub : @NanothatGA

Courriel : g.a.globaleinnovation@gmail.com


<ElicitationsGroup message="Pour adapter ce README à l'architecture exacte de ton dépôt :">
  <Elicitation label="Adapter le README à une stack 100 % Python ou 100 % Node.js" query="Adapte le README de Didactique Engine pour qu'il reflète uniquement l'architecture réelle de mon code (dis-moi si tu veux 100 % Python, 100 % Node.js/React, ou C++/ESP32)."/>
  <Elicitation label="Générer le fichier .gitignore et la licence MIT assortis" query="Génère les fichiers .gitignore et LICENSE (MIT) prêts à copier-coller pour le dépôt Didactique Engine de G-A Globale Innovation."/>
  <Elicitation label="Ajouter une section Documentation API avec exemples JSON" query="Ajoute une section complète Documentation des Endpoints API avec des exemples de requêtes et réponses JSON au README de Didactique Engine."/>
</ElicitationsGroup>
