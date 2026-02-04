
Cette section décrit l'organisation des fichiers et la configuration initiale du Labo QA IA.

Arborescence du Projet
Nous avons structuré le projet de manière modulaire pour séparer la logique des agents, les outils et les artefacts générés.

<h3 align="left">📁 Architecture du Workspace (Antigravity)</h3>

<table width="100%">
  <thead>
    <tr style="background-color: #f6f8fa;">
      <th align="left" width="40%">Arborescence</th>
      <th align="left" width="60%">Rôle & Responsabilité</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top">
<pre align="left">
qa_labo_ia/
├── <b>.env</b>
├── <b>.env.example</b>
├── <b>main.py</b>
├── <b>src/</b>
│   ├── agents.py
│   ├── tasks.py
│   └── <b>tools/</b>
├── <b>output/</b>
└── <b>tests/</b>
</pre>
      </td>
      <td valign="top">
        <ul>
          <li><code>.env</code> : Secrets et clés API Gemini (Exclue du Git).</li>
          <li><code>main.py</code> : <b>Cerveau de l'orchestration</b> qui lance le Crew.</li>
          <li><code>src/agents.py</code> : Configuration des 4 Personas IA.</li>
          <li><code>src/tasks.py</code> : Définition des objectifs et livrables.</li>
          <li><code>src/tools/</code> : Fonctions d'écriture/lecture de fichiers.</li>
          <li><code>output/</code> : Stockage des fichiers <b>Gherkin (.feature)</b>.</li>
          <li><code>tests/</code> : Stockage des scripts <b>Playwright (.ts)</b>.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>
Configuration des Variables d'Environnement
Le projet utilise python-dotenv pour gérer les secrets.

Créez un fichier nommé .env à la racine du projet.
Ajoutez votre clé API Google Gemini :
GOOGLE_API_KEY=votre_cle_api_ici
Note : Ce fichier contient des informations sensibles et est ignoré par Git.