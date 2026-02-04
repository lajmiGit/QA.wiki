Installation et Configuration de l'Environnement
Ce guide détaille les étapes pour configurer l'environnement de développement pour utiliser CrewAI avec Gemini.

Packages Installés
Nous avons installé les bibliothèques suivantes :

crewai : Un framework permettant d'orchestrer des agents IA autonomes capables de collaborer pour résoudre des tâches complexes.
langchain-google-genai : L'intégration officielle permettant d'utiliser les modèles Google Gemini au sein de l'écosystème LangChain.
python-dotenv : Un utilitaire pour charger les variables de configuration (comme les clés API) depuis un fichier .env, assurant la sécurité et la flexibilité du projet.
Procédure d'Installation
1. Création d'un environnement virtuel
Il est recommandé d'utiliser un environnement virtuel pour isoler les dépendances du projet et éviter les conflits avec d'autres projets Python.

python3 -m venv .venv
2. Installation des dépendances
Une fois l'environnement créé, nous installons les packages nécessaires :

.venv/bin/pip install crewai langchain-google-genai python-dotenv
3. Vérification
Pour s'assurer que tout est correctement installé, vous pouvez tester les imports :

.venv/bin/python3 -c "import crewai, langchain_google_genai, dotenv; print('Installation réussie')"