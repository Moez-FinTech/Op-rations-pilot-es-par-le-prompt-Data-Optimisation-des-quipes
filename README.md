# Opérations pilotées par le prompt — Data & Optimisation des équipes

> Traduire des problèmes opérationnels réels en requêtes exploitables par l'IA,  
> puis produire des tableaux de bord et modèles de décision via Excel, Power BI et Power Platform.

---

## Ce que contient ce dépôt

Ce dépôt documente une approche concrète de la gestion opérationnelle augmentée par l'IA.  
La compétence centrale n'est pas la maîtrise technique du code — c'est **la structuration du problème**.

La chaîne est toujours la même :

```
Problème opérationnel (réel, complexe, contraint)
        ↓
Structuration analytique (variables, contraintes, objectifs)
        ↓
Ingénierie de requête (traduire le problème en prompt exploitable)
        ↓
Outil (Excel / Power BI / Power Platform)
        ↓
Décision opérationnelle (actionnable, documentée, défendable)
```

Cette approche a été développée et appliquée dans des contextes de management IT et de support infrastructure,  
avec des équipes multi-sites, des engagements SLA et des charges de travail imprévisibles.

---

## Cas 1 — Redistribution de charge & optimisation SLA

### Contexte

- Équipe de 8 techniciens support
- ~20 tickets L1/L2 par jour
- ~3 heures d'interventions non programmées par jour
- Observation : quasi-zéro incident les jeudis et vendredis

### Problème

L'équipe fonctionnait comme un pool indifférencié, ce qui entraînait :
- Concurrence entre tickets prioritaires et interventions planifiées
- Sureffectif le vendredi, sous-effectif le lundi
- Aucune visibilité sur le respect des SLA individuel ou collectif

### Approche par ingénierie de requête

Structuration des variables opérationnelles (volume de tickets par jour, charge d'interventions, pics et creux, contraintes de ressources) en une séquence de prompts pour modéliser la segmentation optimale de l'équipe et identifier la configuration minimale permettant d'atteindre un objectif de résolution t+3.

### Résultat

Trois pools fonctionnels :

| Pool | Effectif | Responsabilité |
|------|----------|----------------|
| Traitement des tickets | 3 | Triage L1/L2, objectif SLA t+3 |
| Interventions directes | 3 | Sur site, planifié et non planifié |
| Amélioration continue | 2 | Analyse des pannes récurrentes, montée en compétence utilisateurs |

Jeudi/vendredi : protocole de couverture réduite activé automatiquement sur la base des données historiques d'incidents.

### Outils

- **Excel** — modèle de charge, simulation de dimensionnement des pools
- **Power BI** — tableau de bord KPI/SLA (volume de tickets, temps de résolution, taux d'intervention)
- **Power Platform** — routage des alertes et déclencheurs d'escalade

---

## Cas 2 — Continuité d'activité face aux absences imprévisibles

### Contexte

Les arrêts maladie et absences imprévues créent des ruptures de couverture qu'un planning statique ne peut pas absorber.  
Le lead technique est théoriquement capable d'assurer des interventions terrain — mais il ne doit pas le faire.

> Une erreur terrain au niveau lead détériore durablement l'autorité et la confiance de l'équipe.  
> La valeur du lead est dans la coordination et l'escalade, pas dans l'exécution de tâche.

### Problème

Sans protocole de continuité prédéfini, la gestion des absences se résume à de l'improvisation :
- Le lead intervient → risque de crédibilité
- Les collègues couvrent informellement → dégradation silencieuse du SLA
- Aucune trace, aucune responsabilité, aucune donnée

### Approche par ingénierie de requête

Modélisation de l'absence non pas comme une crise, mais comme une **variable probabiliste** — attendue, gérable, documentable.  
Conception via prompt d'une matrice de continuité couvrant :
- Les scénarios d'absence simple
- Les scénarios d'absences simultanées
- Les seuils de déclenchement et les chaînes d'approbation

### Résultat

**Protocole technicien volant (*multisite*) :**

- Un technicien pré-autorisé avec mobilité multi-sites absorbe les ruptures de couverture
- L'activation requiert la validation du DSI ou du chef de projet (documentée, pas ad hoc)
- Seuil : déclenché dès X absences simultanées dépassant la capacité du pool

**Logique de gouvernance intégrée au modèle :**

| Rôle | Remplacement terrain | Couverture tickets | Escalade |
|------|---------------------|-------------------|---------|
| Lead | ❌ Jamais | ✅ Coordination uniquement | ✅ Responsable |
| Technicien volant | ✅ Recours principal | ✅ Si nécessaire | ❌ |
| Technicien pair | ⚠️ Dernier recours | ✅ | ❌ |

**Livrable :** matrice de continuité sous Excel, croisant scénarios d'absence, options de couverture disponibles et responsables d'escalade. Intégrée au même tableau de bord Power BI que le Cas 1.

### Outils

- **Excel** — matrice de scénarios d'absence, simulation de couverture
- **Power BI** — vue temps réel des effectifs et disponibilités
- **Power Platform** — workflow de déclaration d'absence, notification automatique du lead

---

## GitHub en contexte Infra : assumer les nouveaux outils

GitHub n'est plus réservé aux développeurs.

Dans un contexte d'infrastructure IT, ce dépôt représente quelque chose de différent : un espace pour **tester des idées, structurer des raisonnements opérationnels et se forger une maîtrise progressive des outils de data et d'automatisation**. Ce n'est pas un portfolio de code — c'est un journal de méthode.

Assumer que l'on construit ses compétences Power BI ou Power Platform avec l'aide de l'IA n'est pas une faiblesse. C'est une posture professionnelle honnête et de plus en plus pertinente. Un technicien infra qui sait formuler le bon problème, interroger les bons outils et interpréter les résultats pour prendre une décision — c'est exactement ce que les équipes DSI recherchent aujourd'hui.

Ce dépôt en est la démonstration directe.

---

## Réalisé avec Claude IA (Anthropic)

Les cas documentés ici ont été structurés et développés en collaboration avec **Claude**, l'assistant IA d'Anthropic.

Le travail d'ingénierie de requête ne consiste pas à déléguer la réflexion à l'IA — il consiste à **formuler précisément un problème opérationnel réel** pour en extraire une modélisation utile. L'expertise métier (connaissance du terrain, des contraintes de gouvernance, des dynamiques d'équipe) reste humaine. L'IA accélère la structuration et la mise en forme.

Cette transparence est intentionnelle : dans un environnement professionnel où les outils IA deviennent des amplificateurs de compétence, savoir les utiliser avec discernement est une compétence à part entière.

---

## Positionnement

Ces cas illustrent un ensemble de compétences transférables :

- **Analyse opérationnelle** — identifier le vrai problème derrière le symptôme visible
- **Ingénierie de requête** — formuler des prompts qui produisent des résultats actionnables
- **Conscience de la gouvernance** — intégrer les chaînes de validation et les périmètres de rôles dans les modèles
- **Agnosticisme outillage** — la logique guide le choix de l'outil, pas l'inverse

Pertinent pour : coordination IT, gestion de service delivery, planification des effectifs, reporting KPI/SLA.

---

## À propos

Ces méthodes ont été développées au sein de **MTC Computing** (SIREN 820 341 568),  
structure de conseil indépendante active depuis 2016,  
opérant à l'intersection de l'infrastructure IT, de l'ERP (SAP FICO) et du pilotage par la donnée.

---

*Contact : [linkedin.com/in/moez-lagha](https://linkedin.com/in/moez-lagha)*
