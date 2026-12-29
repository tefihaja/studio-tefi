# Studio Tefi

Planning éditorial, production, Projection, Business et facturation.

Fichiers du site :
- `index.html` : l'application
- `sw.js` : le mode hors connexion (à garder à côté de `index.html`)
- `versions/` : les anciennes versions archivées

Pour retrouver tes données sur tous tes appareils, active la synchro GitHub dans **Réglages** avec un jeton qui a la permission `gist`.

## Comptes en ligne (version 5.0, Supabase)

- `supabase-setup.sql` : à coller une seule fois dans Supabase → SQL Editor → Run. Il crée les tables, les comptes admin/assistante, les règles de sécurité et l'espace photos. Il peut être relancé sans perte de données.
- La clé écrite dans `index.html` est la clé **publique** (publishable). Ne jamais y mettre la clé « secret » / « service_role ».
- Le premier compte créé devient admin. Les suivants attendent ta validation dans Réglages → Comptes.

## Version 6.0

- Le site est maintenant découpé en `index.html` + `app.css` + `app.js` : **mets les trois fichiers** sur GitHub (plus `sw.js`).
- `supabase-setup.sql` a changé (tâches, demandes, signature) : relance-le une fois dans Supabase → SQL Editor → Run. Tes données ne sont pas touchées.
- `studiotefi-v6.0.html` est l'archive en un seul fichier, comme les anciennes versions.

## Version 8.1

- Mets sur GitHub les 4 fichiers ensemble : `index.html`, `app.css`, `app.js` et `sw.js`. S'il en manque un, la barre du bas peut mal s'afficher.
- `supabase-setup.sql` n'a pas changé. Les images des contenus sont réduites (320 px) et rangées avec le contenu.
- La taille du texte et les éléments ouverts récemment restent sur chaque appareil.
- La version précédente est gardée dans `versions/v8.0/`.
- Ne mets pas en ligne le fichier `studio-tefi-sauvegarde-…json` : il contient tes vraies données.

## Version 8.0

- Mets sur GitHub : `index.html`, `app.css`, `app.js` et `sw.js`. Le dossier `fonts/` ne sert plus : le site utilise la police de l'appareil.
- `supabase-setup.sql` n'a pas changé. Les événements sont rangés avec les rendez-vous et suivent le même droit d'accès.
- La version précédente est gardée dans `versions/v7.0/`.
- Ne mets pas en ligne le fichier `studio-tefi-sauvegarde-…json` : il contient tes vraies données.

## Version 7.0

- Mets sur GitHub : `index.html`, `app.css`, `app.js`, `sw.js` et le dossier `fonts/` (la police de l'interface et sa licence).
- `supabase-setup.sql` n'a pas changé : rien à relancer si la version 6 fonctionne déjà.
- Le rapport de l'assistante est rangé avec ses demandes. Elle peut l'envoyer si le droit « demandes » est actif dans Réglages.
- La version précédente est gardée dans `versions/v6.2/`.
