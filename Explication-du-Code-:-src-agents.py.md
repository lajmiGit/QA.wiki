<h2 align="left">🧠 Analyse Technique : src/agents.py</h2>

<p>Ce fichier constitue le "centre nerveux" de notre système. Il utilise la librairie <b>CrewAI</b> pour instancier des agents autonomes dotés de personnalités et d'objectifs spécifiques.</p>

<hr />

<h3 align="left">💡 Concepts Clés de CrewAI</h3>
<p>Chaque agent est défini par trois piliers fondamentaux qui orientent le comportement du LLM :</p>

<table width="100%">
  <tr style="background-color: #f6f8fa;">
    <th width="20%">Attribut</th>
    <th width="80%">Définition & Impact</th>
  </tr>
  <tr>
    <td><b>Role</b></td>
    <td>Le titre du poste. Définit l'identité du LLM (ex: "Ingénieur SDET").</td>
  </tr>
  <tr>
    <td><b>Goal</b></td>
    <td>L'objectif précis. Définit ce que l'agent doit accomplir impérativement.</td>
  </tr>
  <tr>
    <td><b>Backstory</b></td>
    <td>Le contexte et la personnalité. Injecte de la profondeur et impose un style de rédaction (expert, rigoureux, etc.).</td>
  </tr>
</table>

<hr />

<h3 align="left">🔍 Analyse du Code Ligne par Ligne</h3>

<h4 align="left">1. Configuration et Imports</h4>
<p>Nous utilisons <code>langchain_google_genai</code> pour interfacer CrewAI avec l'écosystème Google Cloud.</p>
<pre style="background-color: #f6f8fa; padding: 10px; border-radius: 5px;">
from crewai import Agent
from langchain_google_genai import ChatGoogleGenerativeAI
import os
from dotenv import load_dotenv

load_dotenv() # Charge la clé GOOGLE_API_KEY en toute sécurité
</pre>

<h4 align="left">2. Initialisation du LLM (Le Cerveau)</h4>
<p>Le paramétrage du modèle est crucial pour la qualité de la QA :</p>
<ul>
  <li><b>Model (gemini-1.5-flash) :</b> Choisi pour sa rapidité d'exécution et son efficacité sur les tâches logiques et de code.</li>
  <li><b>Temperature (0.2) :</b> Une valeur basse garantit un comportement <b>déterministe</b>. On évite la "