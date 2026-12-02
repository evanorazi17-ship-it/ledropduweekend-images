# Banque de logos des clubs amateurs (@ledropduweekend)

Fichiers : `<slug>.jpg`, 150×150 px. Le slug est le nom du fichier logo sur rugbyamateur.fr :
`https://rugbyamateur.fr/wp-content/uploads/2025/08/<slug>.jpg`. Les slugs se lisent dans les tableaux de classement du site, dans l'attribut alt ou dans le src des img.

Rempli le 2 déc. 2026 : les 48 clubs de Fédérale 1 (saison 2026-27). La correspondance nom court → slug est dans le dict LOGO de ../apercu-federale-1-j10/generateur.py.

## Ajouter des logos (autres divisions)
Le proxy du cloud bloque rugbyamateur.fr (curl, WebFetch, device_bash). La méthode qui marche passe par le navigateur intégré de l'app Claude sur le Mac d'Evan (outils `mcp__remote-devices__Claude_Browser__*`) :
1. Ouvrir une page rugbyamateur.fr avec preview_start, par ex. le classement de la division.
2. Exécuter avec javascript_tool une fonction qui lit chaque `/wp-content/uploads/2025/08/<slug>.jpg`, le convertit en base64 avec FileReader et renvoie des lignes `slug base64`. Mettre au moins 24 slugs par appel.
3. Le résultat est trop gros pour être affiché, donc l'outil l'enregistre dans un fichier tool-results. Le décoder en Python sans le lire : json.loads du champ text, découpé avant "\n\n(captured", puis une ligne par logo.
