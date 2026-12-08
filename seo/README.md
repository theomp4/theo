# ReviewMaker : audit SEO et plan d'action

Audit du site en ligne **reviewmaker.fr**, fait le 8 décembre 2026.

Le site tourne sur **Shopify** : son code n'est pas dans ce dépôt git, il est dans l'admin Shopify
(Boutique en ligne > Thèmes). Tout ce dossier est donc **prêt à copier-coller dans Shopify** : rien n'est
encore en ligne.

```
seo/
├── README.md                          ← ce fichier : audit + plan d'action
├── images/rm26-og-image.jpg           ← image de partage 1200×630 (Facebook, WhatsApp, LinkedIn, Google)
├── shopify/snippets/rm-seo.liquid     ← balises de partage + données structurées (Google + IA)
├── shopify/sections/rm-faq.liquid     ← FAQ visible sur la page d'accueil
├── pages/                             ← 6 pages à créer (métiers, à propos, modèle de page ville)
└── blog/                              ← 3 articles à publier dans le blog « Actualités »
```

---

## 1. Pourquoi vous ne sortez pas sur Google

### Ce qui va bien

- Titre et méta-description de l'accueil bons (« Création de site internet pour commerçants, dès 990 € »).
- Une seule balise H1, `lang="fr"`, balise canonique, HTTPS, site rapide, images avec texte alternatif.
- Le contenu est dans le HTML (Google et les IA le lisent sans JavaScript).
- `robots.txt` autorise tous les robots, y compris ceux de ChatGPT, Claude et Perplexity.
- Les pages d'exemple (commerces fictifs) sont en `noindex` : c'est voulu, c'est bien.

### Les vrais problèmes, par ordre d'importance

| # | Problème | Pourquoi ça bloque | Correction |
|---|----------|--------------------|------------|
| 1 | **Le site n'a quasiment qu'une page.** Accueil + 1 produit. Le sitemap des pages est vide et le blog n'a aucun article. | Google ne peut pas classer un site d'une page sur des dizaines de recherches (« site internet restaurant », « site pour coiffeur », « création site internet + ville »…). « Création de site internet » seul est l'une des requêtes les plus disputées de France. | Créer les pages de `pages/` et les articles de `blog/`. |
| 2 | **Aucune présence locale** : pas de ville, pas d'adresse, pas de téléphone, pas de fiche Google Business Profile reliée. | Vos clients cherchent surtout près de chez eux (« création site internet Toulouse »). Sans ville, Google ne sait pas où vous montrer. | Fiche Google Business Profile + ville sur le site + pages ville (section 3). |
| 3 | **Mentions légales incomplètes** : « [À COMPLÉTER : Prénom Nom] », « [À COMPLÉTER : SIRET] », adresse, médiateur. | Signal de confiance très négatif pour Google (critères E-E-A-T) et pour les clients. C'est aussi une **obligation légale** (LCEN) : amende possible. | Remplir dans Paramètres > Politiques > Mentions légales. |
| 4 | **La marque est inconnue sur le web.** Une recherche « reviewmaker.fr ReviewMaker » ne renvoie rien sur vous. Aucun lien externe, aucun réseau social relié. | Google et les IA recommandent les entreprises dont d'autres sites parlent. | Annuaires, réseaux, liens depuis les sites clients (section 4). |
| 5 | **Pas d'image de partage** (`og:image`) ni de balises Twitter sur l'accueil. | Lien partagé sur WhatsApp/Facebook/LinkedIn = pas d'aperçu, moins de clics. | `rm-seo.liquid` + `images/rm26-og-image.jpg`. |
| 6 | **Données structurées minimales** : un seul bloc `Organization`, sans FAQ, sans service détaillé. | Les IA (ChatGPT, Claude, Perplexity, Gemini) et Google s'appuient sur ces données pour comprendre qui vous êtes et à quel prix. | `rm-seo.liquid` (Organization + WebSite + Service + FAQPage). |
| 7 | **Nom de marque incohérent** : « ReviewMaker » (accueil) et « Review Maker » (produit, blog, mentions légales, `– Review Maker` dans les titres). | Google et les IA peuvent croire à deux entités. | Choisir **ReviewMaker** partout. Paramètres > Nom de la boutique, et titres SEO. |
| 8 | **Pages vides indexables** : `/blogs/actualites` (aucun article), `/collections/all`, `/collections/frontpage`, sans méta-description. | Pages pauvres qui diluent la qualité perçue du site. | Se règle quand les articles sont publiés. Ajouter une méta-description à chaque collection. |
| 9 | **`/pages/contact` affiche une copie de l'accueil**. | Pas grave (sa canonique pointe vers l'accueil), mais il n'existe aucune vraie page Contact. | Facultatif : remplacer par une vraie page Contact (e-mail, téléphone, adresse, zone). |

À noter : `/llms.txt` et `/agents.md` sont **générés automatiquement par Shopify** (ils parlent de la
boutique et du paiement, pas de vos sites). Shopify ne permet pas de les modifier depuis le thème. La page
`/pages/a-propos` joue ce rôle pour les IA : un résumé factuel de qui vous êtes.

---

## 2. Installation dans Shopify (1 h environ)

**Avant tout : dupliquer le thème** (Boutique en ligne > Thèmes > … > Dupliquer) pour pouvoir revenir en arrière.

1. **Image de partage** : Contenu > Fichiers > Importer `images/rm26-og-image.jpg` (garder ce nom).
2. **Snippet SEO** : Thèmes > … > Modifier le code > Snippets > Ajouter `rm-seo`, coller `shopify/snippets/rm-seo.liquid`.
   Dans `layout/theme.liquid`, juste avant `</head>`, ajouter `{% render 'rm-seo' %}`.
   Puis **supprimer** l'ancien `<script type="application/ld+json">` « Organization » de l'accueil et les
   anciennes balises `og:` (sinon elles sont en double).
3. **FAQ** : Sections > Ajouter `rm-faq`, coller `shopify/sections/rm-faq.liquid`. Dans l'éditeur du thème,
   ajouter la section « RM · Questions fréquentes » avant « Voyez votre site avant de payer ».
4. **Pages** : Boutique en ligne > Pages > Ajouter, pour chaque fichier de `pages/`. Le commentaire en haut
   de chaque fichier donne le titre, l'URL, le titre SEO et la méta-description. Coller le reste en mode HTML (`<>`).
   Puis ajouter ces pages au **menu** (Navigation) : un menu « Sites web » avec Restaurant, Coiffeur & barbier,
   Garage, Artisan ; « À propos » dans le pied de page. **Une page non reliée depuis le menu est mal indexée.**
5. **Articles** : Boutique en ligne > Articles de blog > Créer, pour chaque fichier de `blog/`. Publier un article
   par semaine plutôt que les trois le même jour.
6. **Vérifier** : coller l'URL de l'accueil dans https://search.google.com/test/rich-results (doit afficher
   Organisation, FAQ, Service sans erreur) et dans https://www.opengraph.xyz (doit afficher l'image).

Les `[CROCHETS]` (téléphone, adresse, ville, nom, réseaux) sont à remplir par vous : je ne les ai pas inventés.

---

## 3. Google : ce qui compte le plus et se fait hors du site

1. **Google Search Console** (https://search.google.com/search-console) : ajouter `reviewmaker.fr`
   (propriété « Domaine », ou « Préfixe d'URL » avec la balise de vérification à coller dans `rm-seo.liquid`).
   Soumettre `https://reviewmaker.fr/sitemap.xml`. Puis « Inspection de l'URL » > « Demander l'indexation »
   pour l'accueil et chaque nouvelle page.
2. **Fiche Google Business Profile** (https://business.google.com) : c'est **le levier n° 1** pour une
   entreprise de services locale.
   - Catégorie principale : « Concepteur de sites Web » ; secondaires : « Service de marketing internet ».
   - Si vous travaillez depuis chez vous : « entreprise de services de proximité », adresse masquée, zones desservies = vos villes.
   - Description reprenant les mots « création de site internet », « commerçants », « artisans », « 990 € », votre ville.
   - Lien vers `https://reviewmaker.fr`, photos de vos sites, **demander un avis à chaque client** (avec votre propre tag NFC !).
3. **Ville** : vos exemples montrent un client réel à Toulouse (Velman). Si vous êtes basé là, mettez
   « Toulouse » dans le texte d'accueil (ex. sous-titre « Sites internet pour commerçants et artisans, à
   Toulouse et partout en France ») et créez la page `creation-site-internet-toulouse` avec `pages/modele-page-ville.html`.
4. **Mêmes informations partout** (nom, adresse, téléphone) : site, fiche Google, mentions légales, annuaires.

---

## 4. Apparaître dans ChatGPT, Claude, Perplexity, Gemini

Ces assistants ne « connaissent » pas une entreprise par magie : ils lisent le web, via des moteurs de recherche.

| Assistant | D'où viennent ses résultats web |
|-----------|---------------------------------|
| ChatGPT (recherche) | principalement l'index **Bing** + son robot OAI-SearchBot |
| Claude | un moteur de recherche web partenaire + son robot Claude-User / ClaudeBot |
| Perplexity | son propre index + Bing / Google |
| Gemini, AI Overviews | **Google** |
| Copilot | **Bing** |

Actions concrètes :

1. **Bing Webmaster Tools** (https://www.bing.com/webmasters) : importer le site depuis Search Console en
   un clic, soumettre le sitemap. **Indispensable pour ChatGPT et Copilot.** Coller le code `msvalidate.01`
   dans `rm-seo.liquid` si demandé.
2. **Robots** : déjà autorisés par le `robots.txt` de Shopify. Ne rien bloquer.
3. **Page `/pages/a-propos`** et FAQ : phrases simples et factuelles (« ReviewMaker crée des sites internet
   pour commerçants, payés une fois, dès 990 € »). Les IA reprennent mot pour mot ce genre de phrase.
4. **Être cité ailleurs** : c'est ce qui fait le plus pour les IA. Par ordre de facilité :
   - Pied de page de **chaque site client** : « Site créé par ReviewMaker » avec un lien vers reviewmaker.fr
     (demander l'accord du client). Velman.fr en premier.
   - Profils complets et identiques : Google Business Profile, LinkedIn (page entreprise), Instagram, Facebook,
     Pages Jaunes (gratuit), Malt, annuaire-entreprises.data.gouv.fr (automatique avec le SIRET), Societe.com.
   - Avis clients sur Google Business Profile (et éventuellement Trustpilot).
   - Répondre sur des forums ou groupes de commerçants (Reddit r/france, groupes Facebook de commerçants
     de votre ville), sans spam : les IA s'appuient beaucoup sur ces discussions.
   - Articles ou interviews dans la presse locale, la CCI ou la CMA de votre département.
5. Ajouter les URL de ces profils dans `sameAs` de `rm-seo.liquid` une fois créés.

---

## 5. Ordre conseillé

| Quand | Action |
|-------|--------|
| Jour 1 | Remplir les mentions légales · Search Console + Bing Webmaster Tools · sitemap soumis |
| Jour 1 | Créer la fiche Google Business Profile |
| Semaine 1 | Installer `rm-seo` + FAQ + image de partage · unifier le nom « ReviewMaker » |
| Semaine 1 | Publier les 4 pages métier + À propos, les ajouter au menu, demander l'indexation |
| Semaines 2 à 4 | 1 article de blog par semaine · page de votre ville · lien « Site créé par ReviewMaker » chez les clients |
| Ensuite | 2 articles par mois · 1 avis Google par client · page ville pour chaque nouvelle ville où vous avez un client |

**Délai réaliste** : Google met en général 4 à 12 semaines à indexer et classer un nouveau contenu. Pour un
nouveau site sur une requête nationale comme « création site internet », il faut des mois et des liens.
Sur « création site internet + votre ville », « site internet restaurant pas cher » ou « site internet sans
abonnement », vous pouvez apparaître beaucoup plus vite.

Pour mesurer : Search Console > Performances (requêtes, impressions, clics), à regarder une fois par mois.
