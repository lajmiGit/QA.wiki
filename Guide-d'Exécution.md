
Ce guide explique comment lancer le Labo QA IA pour transformer une User Story en tests automatisés.

Pré-requis
Assurez-vous d'avoir suivi le guide d'installation et configuré votre fichier .env avec la clé API GOOGLE_API_KEY.

Lancement du Cycle QA
Pour lancer le cycle complet (Analyse -> Design -> Code -> Revue), exécutez la commande suivante depuis la racine du projet :

.venv/bin/python3 main.py
Déroulement
Initialisation : Le script charge les agents et le modèle Gemini.
Input : Une User Story par défaut (US01 - Recherche Produit) est injectée.
Analyse : L'agent Analyste décortique l'US.
Design : L'agent Designer crée les scénarios Gherkin.
Développement : L'agent SDET génère le code Playwright (Page Object Model).
Revue : L'agent Superviseur valide le travail.
Résultats
Les logs d'exécution s'afficheront dans le terminal. Le résultat final consolidé sera sauvegardé dans output/final_result.md.

Note : Dans une version future, les fichiers .feature et .ts seront générés physiquement dans leurs dossiers respectifs.