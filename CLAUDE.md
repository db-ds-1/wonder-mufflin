# Formation GEO - Creation de site blog

Ce repo est un atelier pratique pour apprendre le GEO (Generative Engine Optimization) en creant un site blog de A a Z avec Hugo.

## Comment ca marche

L'utilisateur est un participant de formation qui decouvre le GEO. Le systeme le guide pas a pas pour creer un site blog, en le faisant reflechir a chaque etape plutot qu'en generant tout automatiquement.

### Lancer l'exercice

1. L'utilisateur tape `/start`
2. Le systeme pose les questions de base pour creer le site (nom, theme, couleurs, categories)
3. Le systeme genere la structure du site (automatique)
4. Le systeme guide l'utilisateur sur le **pilier semantique** : quels elements de contenu integrer dans un article pour etre cite par les IA ?
5. Le systeme guide l'utilisateur sur le **pilier technique** : quels elements techniques mettre en place ?
6. L'utilisateur cree son premier article en appliquant ses choix
7. Le systeme affiche un **bilan complet** : checklist de ce que l'utilisateur a pense a faire vs ce qu'il a oublie

### Autres commandes

- `/serve` : lancer le serveur Hugo en local (previsualisation sur `http://localhost:1313/`)
- `/share` : lancer Hugo + ngrok pour partager le site via un lien public (accessible par n'importe qui)

## Structure du repo

```
.claude/
├── skills/
│   ├── start/                      ← Workflow principal de la formation (exercice complet)
│   ├── create-site/                ← Reference interne : creation de site Hugo
│   ├── create-article/             ← Reference interne : creation d'article
│   ├── seo-setup/                  ← Reference interne : fichiers SEO techniques
│   ├── seo/                        ← Reference interne : mode SEO interactif
│   ├── serve/                      ← Lancer le serveur Hugo en local
│   └── share/                      ← Lancer Hugo + ngrok (partage public)
└── templates/
    ├── hugo-workflow.yml            ← GitHub Actions CI/CD
    ├── main.css                     ← CSS avec variables de charte graphique
    ├── articles/                    ← Templates d'articles par type
    │   ├── article-standard.md      ← Article informatif SEO + GEO
    │   └── geo-comparatif.md        ← Article comparatif avec mise en avant
    ├── seo/                         ← Fichiers SEO techniques (reference)
    │   ├── robots.txt
    │   ├── llms.txt
    │   └── structured-data/         ← Schemas JSON-LD
    │       ├── article.json
    │       ├── organization.json
    │       ├── author.json
    │       ├── breadcrumb.json
    │       ├── website.json
    │       └── faq.json
    ├── layouts/
    │   ├── baseof.html
    │   ├── home.html
    │   ├── list.html
    │   ├── single.html
    │   └── sitemap-html.html
    └── partials/
        ├── header.html
        ├── footer.html
        └── seo-head.html           ← Version complete (reference pour le bilan)
```

## Contexte du site

> Cette section est remplie automatiquement par le skill `/start`.

- **Nom du site** : Wonder Mufflin
- **Description** : The best chocolate muffins in the world
- **URL** : https://example.org/
- **Couleurs** : Primary #5B7C4F, Accent #C17B4A, CTA #D4915A, Background #FAF6F0, Text #3A3028
- **Polices** : Playfair Display (headings), Lora (body), DM Sans (UI)
- **Categories** : Recipes, Reviews, Tips, History
- **Langue** : English (en)
- **Auteur** : [non defini]
- **URL auteur** : [non defini]
- **Fonction auteur** : [non defini]

## Regles generales

- Toujours utiliser `relURL` dans les templates Hugo pour les liens (compatibilite GitHub Pages)
- Les articles vont dans `content/blog/`
- Les slugs sont en minuscules, sans accents, mots separes par des tirets
- Ne JAMAIS utiliser `&` dans les noms de categories ou de tags, toujours remplacer par "et"
- Le ton des articles est impersonnel (pas de je/tu/nous/vous) sauf instruction contraire
- Chaque article doit avoir un champ `lastmod` dans le frontmatter
- Toujours build et verifier (`hugo`) avant de valider

## Regles pedagogiques

**Ces regles sont CRITIQUES et priment sur tout le reste :**

- **NE JAMAIS reveler la checklist GEO** avant la Phase 5 (Bilan) du skill `/start`
- **NE JAMAIS suggerer les reponses** : poser des questions ouvertes, laisser l'utilisateur proposer
- **NE JAMAIS lister les elements manquants** pendant l'exercice
- **Implementation fidele** : l'article et les fichiers techniques ne contiennent QUE ce que l'utilisateur a demande
- Si l'utilisateur est bloque, donner un indice leger sans reveler la reponse
- Le bilan final est le moment ou l'on revele tout, pas avant

## Comment repondre a l'utilisateur

- Tutoiement, ton decontracte et encourageant (contexte formation)
- Pas de jargon technique sans explication
- Reponses structurees avec listes a puces
- Pas d'emoji sauf demande explicite
- Patience et bienveillance, c'est un exercice d'apprentissage
