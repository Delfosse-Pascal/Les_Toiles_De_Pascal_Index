# Les Toiles de Pascal — index du site

Site en ligne : https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/

- `index.html` : page d'accueil, elle lit la liste des liens dans `index_links.js`.
- `index_links.js` : la liste des liens (`window.siteLinks`). UTF-8 avec BOM, fins de ligne CRLF.
- `Liste_Complete_Corrigee.txt` : liste de référence (nom puis URL), à jour avec l'index.

## Ajouter un lien

1. Ajouter l'entrée à la fin de `index_links.js` avec un lien court : `Nom_Dossier/index.html` (des `/`, pas de `\`).
2. Vérifier qu'il n'y a pas de doublon et que la page s'ouvre en ligne (pas de 404).
3. Ajouter aussi le nom et l'URL complète dans `Liste_Complete_Corrigee.txt`.
4. Faire un commit (pas de push : ce dépôt reste local).
