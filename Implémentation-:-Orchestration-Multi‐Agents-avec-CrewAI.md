Implémentation : Orchestration Multi-Agents avec CrewAI
1. Pourquoi le choix de CrewAI ?
Pour ce projet, CrewAI a été sélectionné comme orchestrateur principal. Contrairement à une simple automatisation linéaire, CrewAI permet de simuler une équipe QA complète où chaque agent possède une autonomie de réflexion et des outils spécifiques.

Points clés de la solution :
Collaboration hiérarchique : Les agents communiquent entre eux pour valider les étapes (ex: l'automatisateur ne commence pas tant que le Gherkin n'est pas validé).

Gestion du Contexte : Les agents conservent la mémoire des interactions précédentes, crucial pour maintenir la cohérence entre l'US et le code.

Extensibilité : Possibilité d'ajouter des outils (Tools) personnalisés pour scanner le DOM de Juice Shop ou interagir avec Jira/Xray.

2. Définition de l'Équipe (Crew)
Le "Crew" est composé de trois agents spécialisés. Voici leur configuration technique :

A. QA Analyst Agent
Rôle : Expert en analyse fonctionnelle et "Shift-Left".

Objectif : Extraire les règles métier et les points de contrôle techniques à partir du Wiki.

Outil dédié : FileReadTool (pour lire les fichiers Markdown des US).

B. Test Designer Agent
Rôle : Spécialiste BDD (Behavior Driven Development).

Objectif : Transformer l'analyse technique en scénarios de test Gherkin (.feature).

Backstory : Expert en rédaction de critères d'acceptation clairs et non ambigus.

C. SDET Engineer Agent
Rôle : Ingénieur en automatisation Playwright.

Objectif : Traduire les fichiers Gherkin en scripts de tests robustes (TypeScript).

Backstory : Maître du design pattern Page Object Model (POM) et des sélecteurs stables.

3. Workflow des Tâches (Tasks)
Le processus est découpé en tâches séquentielles pour garantir la qualité du livrable final :

<h3 align="left">🔄 Workflow de Production des Tests (Tasks)</h3>

<p>Le processus d'automatisation est orchestré de manière séquentielle. Chaque agent utilise les données produites par l'agent précédent pour garantir une traçabilité totale entre l'exigence métier et le script final.</p>

<table width="100%">
  <thead>
    <tr style="background-color: #f6f8fa;">
      <th align="center">Ordre</th>
      <th align="left">Tâche</th>
      <th align="left">Agent Responsable</th>
      <th align="left">Description & Objectifs</th>
      <th align="left">Livrable (Output)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><b>1</b></td>
      <td><b>Analysis Task</b></td>
      <td><code>QA Analyst</code></td>
      <td>Analyse des User Stories et extraction des règles de gestion (RG) et critères d'acceptation (CA).</td>
      <td><code>spec_analysis.json</code></td>
    </tr>
    <tr>
      <td align="center"><b>2</b></td>
      <td><b>Design Task</b></td>
      <td><code>Test Designer</code></td>
      <td>Transformation des spécifications techniques en scénarios de test au format Gherkin (Given/When/Then).</td>
      <td><code>feature_file.feature</code></td>
    </tr>
    <tr>
      <td align="center"><b>3</b></td>
      <td><b>Scripting Task</b></td>
      <td><code>SDET Engineer</code></td>
      <td>Génération du code Playwright (TypeScript) en respectant le design pattern Page Object Model (POM).</td>
      <td><code>test.spec.ts</code></td>
    </tr>
    <tr>
      <td align="center"><b>4</b></td>
      <td><b>Review Task</b></td>
      <td><code>QA Supervisor</code></td>
      <td>Revue de code, vérification de la robustesse des sélecteurs et analyse du rapport d'exécution.</td>
      <td><code>qa_report.html</code></td>
    </tr>
  </tbody>
</table>