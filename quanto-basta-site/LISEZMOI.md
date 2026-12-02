# Quanto Basta — Site web (proposition)

Site vitrine d'une page, en **italien**, pour le restaurant **Quanto Basta** (Via Palestro 37, Pise).
Design repris du site de référence *Pollo Gigante*, adapté au concept du restaurant :
tapas / cucina toscana + vini naturali + cocktail.

## Contenu
- `index.html` — la page d'accueil.
- `menu.html` — la page menu complète (dédiée).
- `styles.css` — les styles (partagés par les deux pages).
- `main.js` — le JavaScript (menu mobile + animations au défilement).
- `assets/` — 12 images (plats, cocktail, salle, ambiance).

Le hero affiche **deux assiettes rondes qui tournent** ; l'accueil ne montre que **3 plats
« preferiti »**, le reste de la carte est sur `menu.html`. Entièrement **responsive** (mobile/tablette/desktop).

## Comment l'ouvrir
Les images se chargent via des chemins relatifs : il faut servir le dossier, pas double-cliquer le fichier.

```powershell
cd D:\mossala\quanto-basta-site
python -m http.server 8099
```
Puis ouvrir http://localhost:8099/ dans un navigateur.

## Sections
Hero · Atouts (cucina di stagione / vini naturali / cocktail) · Storia · Menù (3 catégories) ·
I preferiti (6 plats) · Galleria · Avis · Prenota + pied de page (adresse, tél, horaires).

## À CONFIRMER / personnaliser (données d'exemple)
Les éléments suivants sont **plausibles mais inventés** — à remplacer par les vraies infos du restaurant :
- **Le menu et les prix** (plats et tarifs donnés à titre d'exemple).
- **Les horaires** (Maps indique une ouverture à 19h ; le détail est une estimation).
- **L'e-mail** `info@quantobasta.it` (placeholder).
- **Les avis** (textes génériques — à remplacer par de vrais avis Google).
- **Les photos** : images d'illustration libres (Unsplash). Idéalement, les remplacer par les
  vraies photos du restaurant (même noms de fichiers dans `assets/`).

Infos **réelles** déjà intégrées : nom, adresse (Via Palestro 37, 56127 Pisa), téléphone
(050 538 1077), note Google (4,7 · 309 avis).

## Mise en ligne
**Déployé sur Vercel (production)** : https://quanto-basta-site.vercel.app
Projet Vercel : `mastefox2742s-projects/quanto-basta-site`.

> ⚠️ La **« Deployment Protection » (Vercel Authentication)** est activée : pour l'instant seul un
> compte Vercel autorisé peut voir le site. Pour le rendre **public**, aller dans
> Vercel → projet `quanto-basta-site` → Settings → Deployment Protection → désactiver
> « Vercel Authentication » (Production).

Redéployer après une modification : `vercel --prod` depuis ce dossier.
