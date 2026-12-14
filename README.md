# Agentic AI – MCP, LangChain & LangGraph

## 1. Présentation du projet

Ce projet consiste à développer un agent intelligent basé sur l'intelligence artificielle agentique, utilisant **LangChain**, **LangGraph** et le protocole **MCP (Model Context Protocol)**.

L'objectif est de permettre à l'utilisateur de poser des questions en langage naturel et d'obtenir des réponses pertinentes à partir de documents PDF, notamment le manuel de l'imprimante PX-200.

Le système exploite une architecture RAG (Retrieval-Augmented Generation) pour rechercher les informations dans les documents et les transmettre au modèle de langage afin de générer des réponses contextualisées.

## 2. Technologies utilisées

- **Python 3.13** : langage de programmation.
- **LangChain** : intégration des modèles et des outils.
- **LangGraph** : orchestration des agents et des workflows.
- **MCP** : communication entre l'agent et les outils externes.
- **ChromaDB** : stockage et recherche vectorielle.
- **Groq** : accès au modèle de langage.
- **Tavily** : recherche d'informations sur le Web.
- **CLIP** : traitement et compréhension des références visuelles.
- **UV** : gestion des dépendances et de l'environnement Python.

## 3. Architecture du projet

```text
mcp-demo-main/
│
├── main.py                 # Point d'entrée de l'application
├── agent_graph.py          # Définition du workflow agentique
├── mcp-server.py           # Serveur MCP
├── ingest.py               # Indexation des documents
│
├── manuels/
│   └── manuel_px200.pdf    # Manuel PDF utilisé pour le RAG
│
├── pyproject.toml          # Configuration et dépendances
├── uv.lock                 # Verrouillage des dépendances
│
├── .venv/                  # Environnement virtuel Python
└── README.md               # Documentation du projet
```

## 4. Prérequis

Avant de lancer le projet, assurez-vous d'avoir installé :

- Python 3.13
- UV
- Visual Studio Code
- Git (facultatif)

## 5. Installation du projet

### Étape 1 : Accéder au dossier du projet

```bash
cd ~/Downloads/Agentic-AI-et-MCP-Langchain-Langgraph-main/mcp-demo-main
```

### Étape 2 : Créer l'environnement virtuel

```bash
uv venv --python 3.13
```

### Étape 3 : Activer l'environnement virtuel

Sur macOS / Linux :

```bash
source .venv/bin/activate
```

### Étape 4 : Installer les dépendances

```bash
uv sync
```

Cette commande installe les dépendances définies dans `pyproject.toml` et utilise le fichier `uv.lock`.

### Étape 5 : Configurer les clés API

Configurer les variables d'environnement nécessaires au projet, notamment les clés API utilisées par Groq et Tavily, selon les noms attendus dans le code source.

Ne jamais publier les clés API dans le dépôt Git ou dans le README.

## 6. Lancement de l'application

Le projet utilise deux processus : un serveur MCP et une application principale.

### Terminal 1 : démarrer le serveur MCP

Ouvrir un premier terminal dans VS Code, puis exécuter :

```bash
cd ~/Downloads/Agentic-AI-et-MCP-Langchain-Langgraph-main/mcp-demo-main
source .venv/bin/activate
python mcp-server.py
```

Le serveur MCP démarre normalement à l'adresse :

```text
http://127.0.0.1:24000/mcp
```

**Important :** laisser ce terminal ouvert pendant toute l'utilisation de l'application.

### Terminal 2 : démarrer l'agent intelligent

Ouvrir un deuxième terminal dans VS Code, puis exécuter :

```bash
cd ~/Downloads/Agentic-AI-et-MCP-Langchain-Langgraph-main/mcp-demo-main
source .venv/bin/activate
python main.py
```

L'application affiche ensuite :

```text
Question (ou 'exit') :
```

L'utilisateur peut alors saisir sa question.

Exemple :

```text
Que contient le manuel PX200 ?
```

Lorsque l'application demande :

```text
Référence image (Entrée si aucune) :
```

Appuyer sur Entrée si aucune référence image n'est nécessaire.

Pour quitter l'application :

```text
exit
```

## 7. Indexation des documents

Le fichier `ingest.py` permet d'indexer les documents PDF et de stocker leurs représentations dans ChromaDB.

Pour reconstruire l'index documentaire :

```bash
source .venv/bin/activate
python ingest.py
```

Cette opération est à effectuer lorsque de nouveaux documents sont ajoutés ou lorsque l'index doit être reconstruit.

Il n'est pas nécessaire de relancer l'indexation à chaque démarrage si les données sont déjà disponibles.

## 8. Exemples de tests

Voici quelques questions permettant de tester le fonctionnement de l'agent :

**Recherche documentaire :**
- Que contient le manuel PX200 ?
- Comment résoudre un problème de voyant rouge clignotant ?
- Que signifie le voyant vert fixe ?

**Assistance et dépannage :**
- Comment résoudre un bourrage papier ?
- Que faire si le voyant rouge reste allumé ?

**Garantie :**
- Comment vérifier la garantie de mon imprimante ?
- Mon numéro de série est PX200-0042. Pouvez-vous vérifier ma garantie ?

**Questions générales :**
- Expliquez-moi le fonctionnement du système.
- Quelles sont les fonctionnalités de cet agent ?

## 9. Dépannage

| Problème | Solution |
|---|---|
| Connection refused | Vérifier que le serveur MCP fonctionne dans le premier terminal. |
| Module not found | Activer l'environnement virtuel et exécuter `uv sync`. |
| Erreur de clé API | Vérifier la configuration des variables d'environnement. |
| Collection ChromaDB introuvable | Vérifier l'indexation des documents avec `python ingest.py`. |
| Port 24000 déjà utilisé | Vérifier qu'aucun autre serveur n'utilise ce port. |

## 10. Commandes essentielles – Récapitulatif

**Démarrage quotidien :**

Terminal 1 :

```bash
cd ~/Downloads/Agentic-AI-et-MCP-Langchain-Langgraph-main/mcp-demo-main
source .venv/bin/activate
python mcp-server.py
```

Terminal 2 :

```bash
cd ~/Downloads/Agentic-AI-et-MCP-Langchain-Langgraph-main/mcp-demo-main
source .venv/bin/activate
python main.py
```

**Installation ou mise à jour des dépendances :**

```bash
uv sync
```

**Réindexation des documents :**

```bash
python ingest.py
```

---

## 11. Conclusion

Ce projet met en œuvre une solution d'intelligence artificielle agentique combinant RAG, LangChain, LangGraph et MCP.

Il permet d'interroger des documents techniques en langage naturel et de fournir des réponses contextualisées, tout en exploitant une architecture modulaire facilitant l'intégration de nouveaux outils et fonctionnalités.

**Projet : Agentic AI – MCP, LangChain & LangGraph**