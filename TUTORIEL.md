# 🚀 Tutoriel : Lancer le Projet d'Agents

Ce tutoriel vous explique comment utiliser ce kit d'agents réutilisables pour vos projets.

## 📋 Prérequis

- Accès à GitHub Copilot (pour utiliser les agents)
- VS Code ou un éditeur compatible
- Ce dépôt cloné ou copié comme base pour votre projet

---

## 🎯 Flux de Travail Recommandé

Il existe deux approches : **workflow guidé** et **workflow direct**.

### Option 1️⃣ : Workflow Guidé (Recommandé pour débuter)

Idéal pour les projets neufs et complexes.

#### Étape 1 : Initialiser le Projet
1. Ouvrez ce dépôt dans VS Code
2. Lancez l'agent **`project-initializer`**
   - Allez dans la palette de commande (`Ctrl+Shift+P`)
   - Tapez `Copilot: Run Agent`
   - Choisissez `project-initializer`
3. Répondez au questionnaire pour décrire votre projet
4. Sauvegardez les réponses dans `docs/project-profile.md`

**Sortie** : Profil de projet + matrice d'adaptation

---

#### Étape 2 : Orchestration & Découverte
1. Lancez l'agent **`speckit-orchestrator`**
   - Décrit votre vision ou problème métier
   - L'agent crée un plan de découverte et d'exécution
2. Consultez le **Decision Log** et la **Dependency Map** générés

**Sortie** : Résumé du périmètre, carte des dépendances, prochaines étapes

---

#### Étape 3 : Spécification des Exigences
1. Lancez l'agent **`speckit-specify`**
   - Fournissez votre énoncé du problème
   - L'agent produit des user stories et critères d'acceptation
2. Sauvegardez dans `templates/spec.md` ou un nouveau fichier

**Sortie** : User stories, critères d'acceptation, exigences non-fonctionnelles

---

#### Étape 4 : Planification Technique
1. Lancez l'agent **`speckit-plan`**
   - Soumettez la spécification de l'étape 3
   - L'agent propose architecture et stratégie de déploiement
2. Sauvegardez dans `templates/plan.md` ou un nouveau fichier

**Sortie** : Décisions d'architecture, analyse des compromis, plan de déploiement/rollback

---

#### Étape 5 : Breakdown en Tâches
1. Lancez l'agent **`speckit-tasks`**
   - Fournissez le plan technique approuvé
   - L'agent crée un backlog exécutable avec dépendances
2. Sauvegardez dans `templates/tasks.md` ou un nouveau fichier

**Sortie** : Backlog de tâches, suggestions de propriétaires, ordre des dépendances

---

#### Étape 6 : Revue de Sécurité
1. **Avant la fusion/livraison**, lancez l'agent **`security-review`**
   - Soumettez votre code/conception
   - L'agent identifie menaces, failles, risques de dépendances
2. Consultez `checklists/security-baseline.md` pour la checklist

**Sortie** : Résultats classés par sévérité, étapes de reproduction, recommandations de correction

---

#### Étape 7 : Revue de Conformité
1. **Avant la livraison en production**, lancez l'agent **`compliance-eu-na`**
   - Soumettez votre conception et processus
   - L'agent vérifie GDPR, NIS2, DORA, CCPA, PIPEDA, SOC2
2. Consultez `checklists/compliance-eu-na.md` pour la checklist

**Sortie** : Matrice de contrôle, liste de risques non-conformes, plan de remédiation

---

### Option 2️⃣ : Workflow Direct (Pour les experts)

Pour des tâches ciblées sans initialisation complète.

| Besoin | Agent | Commande |
|--------|-------|----------|
| Clarifier les exigences rapidement | `speckit-specify` | Lancez directement avec votre énoncé du problème |
| Concevoir l'architecture | `speckit-plan` | Lancez avec une spécification existante |
| Créer des tâches | `speckit-tasks` | Lancez avec un plan approuvé |
| Audit de sécurité | `security-review` | Lancez avec code/conception |
| Audit de conformité | `compliance-eu-na` | Lancez pour vérifier contrôles |

---

## 📁 Où Sauvegarder les Résultats

```
AgentsProject/
├── docs/
│   ├── project-profile.md       ← Profil initial du projet
│   └── adoption-guide.md         ← Documentation d'adoption
├── templates/
│   ├── spec.md                   ← Spécification du projet
│   ├── plan.md                   ← Plan technique
│   └── tasks.md                  ← Backlog de tâches
└── checklists/
    ├── security-baseline.md      ← Checklist de sécurité
    └── compliance-eu-na.md       ← Checklist de conformité
```

---

## ⚙️ Lancer les Agents dans VS Code

### Méthode 1️⃣ : Via la Palette de Commandes
1. Appuyez sur `Ctrl+Shift+P` (Windows/Linux) ou `Cmd+Shift+P` (Mac)
2. Tapez : `Copilot: Run Agent`
3. Sélectionnez l'agent souhaité dans la liste

### Méthode 2️⃣ : Via le Chat Copilot
1. Ouvrez le Chat Copilot (`Ctrl+Shift+I`)
2. Commencez par : `@agent <nom-de-l-agent>`
3. Exemple : `@agent speckit-specify`
4. Posez votre question ou soumettez le contexte

### Méthode 3️⃣ : En Ligne de Commande (si VS Code Terminal)
```bash
copilot-agent run speckit-specify
```

---

## 🔍 Exemple Concret : Créer une API REST

### Étape 1 : `project-initializer`
- Questions : Quel type de projet ? Qui sont les utilisateurs ? Quel risque ?
- Sortie : `docs/project-profile.md`

### Étape 2 : `speckit-specify`
- Entrée : "Nous avons besoin d'une API REST pour gérer les utilisateurs"
- Sortie : 5 user stories, 12 critères d'acceptation

### Étape 3 : `speckit-plan`
- Entrée : Spécification des étapes 1-2
- Sortie : Architecture (Node.js + PostgreSQL), DB schema, auth strategy

### Étape 4 : `speckit-tasks`
- Entrée : Plan de l'étape 3
- Sortie : 8 tâches (DB setup, auth, CRUD endpoints, tests, docs)

### Étape 5 : `security-review`
- Entrée : Code et conception
- Sortie : 3 critiques (injection SQL, auth faible, CORS loose)

### Étape 6 : `compliance-eu-na`
- Entrée : API + stockage de données utilisateur
- Sortie : Obligations GDPR (consent, droit à l'oubli), conformité SOC2

---

## 💡 Bonnes Pratiques

✅ **À faire :**
- Commencer par `project-initializer` pour les projets neufs
- Réutiliser les templates fournis dans `templates/`
- Sauvegarder chaque sortie d'agent
- Adapter les agents à votre contexte organisationnel
- Lancer les revues de sécurité et conformité **avant** la production

❌ **À éviter :**
- Sauter l'étape d'initialisation pour des projets complexes
- Ignorer les recommandations de sécurité/conformité
- Modifier les templates sans versionner
- Lancer les agents sans contexte clair du projet

---

## 📞 Besoin d'Aide ?

- Consultez [README.md](README.md) pour la vue d'ensemble
- Consultez [AGENTS.md](AGENTS.md) pour la liste complète des agents
- Utilisez les templates dans `templates/` comme point de départ
- Vérifiez les checklists dans `checklists/` après chaque agent

---

**Bonne chance ! 🎉**
