
src/agents.py
Ce fichier définit les "cerveaux" de notre système. Nous utilisons la classe 
Agent
 de la librairie CrewAI.

Concepts Clés de CrewAI
Un Agent dans CrewAI est défini par trois attributs principaux qui orientent comportement du LLM (Large Language Model) :

Role : Le titre du poste. Cela dit au LLM "qui il est".
Goal : L'objectif précis. Cela dit au LLM "ce qu'il doit accomplir".
Backstory : Le contexte et la personnalité. Cela donne de la profondeur et des directives implicites sur le style et la qualité attendue.
Analyse du Code Ligne par Ligne
1. Configuration et Imports
from crewai import Agent
from langchain_google_genai import ChatGoogleGenerativeAI
import os
from dotenv import load_dotenv
load_dotenv() # Charge les variables du fichier .env (ex: GOOGLE_API_KEY)
Ici, nous importons ChatGoogleGenerativeAI. C'est le connecteur qui permet à CrewAI de parler avec Google Gemini. load_dotenv() est crucial : il va chercher votre clé API sans qu'on ait besoin de l'écrire en dur dans le code (sécurité).

2. Initialisation du LLM (Le Cerveau)
llm = ChatGoogleGenerativeAI(
    model="gemini-1.5-flash",
    verbose=True,
    temperature=0.2,
    google_api_key=os.getenv("GOOGLE_API_KEY")
)
model="gemini-1.5-flash" : Nous utilisons la version "Flash" car elle est rapide et efficace pour des tâches logiques.
temperature=0.2 : Très important !
Une température proche de 0 (0.2) rend le modèle déterministe et précis.
Une température proche de 1 (0.8) rend le modèle créatif et aléatoire.
Pour du code et de la QA, on veut de la précision, donc 0.2 est idéal.
3. La Classe 
LaboQaAgents
Nous avons regroupé nos agents dans une classe pour pouvoir les instancier facilement.

L'Analyste (Requirement Agent)
def analyst_agent(self):
    return Agent(
        role='Analyste QA (Requirement Agent)',
        goal='Décortiquer les User Stories...',
        backstory="""Vous êtes un expert en analyse métier...""",
        verbose=True,      # Affiche ce que l'agent "pense" dans la console
        allow_delegation=False, # L'agent doit faire le travail lui-même, pas sous-traiter
        llm=llm            # On lui donne le cerveau Gemini configuré plus haut
    )
Pourquoi ce Backstory ? On lui dit qu'il est "expert". Cela incite le modèle à utiliser un vocabulaire professionnel et structuré. On insiste sur la "capacité à transformer des besoins vagues", car c'est le défi principal des User Stories.
Le Designer (BDD Specialist)
def designer_agent(self):
    return Agent(
        role='Designer de Tests (BDD Specialist)',
        ...
        backstory="""Vous êtes un spécialiste du BDD..."""
    )
Spécificité : Son rôle est centré sur le Gherkin. Le backstory mentionne explicitement "Given/When/Then" et "lisible par le métier". Cela force le modèle à produire ce format strict.
Le SDET (Automation Agent)
def sdet_agent(self):
    return Agent(
        role='Ingénieur SDET (Automation Agent)',
        ...
        backstory="""...Vous suivez strictement le pattern Page Object Model..."""
    )
Point Critique : Le prompt insiste sur le Page Object Model (POM). Sans cette instruction dans le backstory, le modèle pourrait générer des scripts simples et "sales" (tout dans un seul fichier). Ici, on lui impose une architecture logicielle propre dès sa définition.
Le Superviseur (QA Lead)
def supervisor_agent(self):
    return Agent(
        role='Superviseur (QA Lead)',
        ...
        allow_delegation=True, # Notez la différence ici !
        llm=llm
    )
Delegation : C'est le seul agent avec allow_delegation=True. Cela signifie que théoriquement, s'il trouve le travail mal fait, il pourrait redemander à un autre agent de corriger (bien que dans notre flux séquentiel actuel, cela soit limité, c'est une capacité importante pour l'auto-correction future).