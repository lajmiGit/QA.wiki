
Cette section décrit l'organisation des fichiers et la configuration initiale du Labo QA IA.

Arborescence du Projet
Nous avons structuré le projet de manière modulaire pour séparer la logique des agents, les outils et les artefacts générés.

qa_labo_ia/
├── .env                  # Fichier de configuration (clés API) - À NE PAS COMMITER
├── .env.example          # Modèle du fichier de configuration
├── main.py               # Point d'entrée principal pour lancer le Crew
├── src/
│   ├── agents.py         # Définition des agents (Analyste, Designer, SDET, Superviseur)
│   ├── tasks.py          # Définition des tâches assignées aux agents
│   └── tools/            # Outils personnalisés (Lecture/Écriture de fichiers)
├── output/               # Dossier de destination pour les fichiers Gherkin (.feature)
└── tests/                # Dossier de destination pour les tests Playwright (.ts)
Configuration des Variables d'Environnement
Le projet utilise python-dotenv pour gérer les secrets.

Créez un fichier nommé .env à la racine du projet.
Ajoutez votre clé API Google Gemini :
GOOGLE_API_KEY=votre_cle_api_ici
Note : Ce fichier contient des informations sensibles et est ignoré par Git.