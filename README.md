# Lotus QS

Lotus QS est un logiciel de gestion pour les quincailleries : ventes, achats, stock de chaque article et crédits clients. Il marche sans internet et vos données restent sur votre ordinateur.

[Télécharger Lotus QS](https://github.com/dekopigold/lotusqs-telechargement/releases/latest/download/LotusQS.zip) (Windows 64 bits, environ 70 Mo). L'essai est complet et gratuit pendant 30 jours.

[![Tableau de bord de Lotus QS](https://produits.pierredegboevi.com/lotusqs/tableau.webp)](https://produits.pierredegboevi.com/lotusqs/)

Les noms et les chiffres de cette capture sont des données de test. D'autres images sont sur la [page de Lotus QS](https://produits.pierredegboevi.com/lotusqs/).

## Ce que fait le logiciel

- Ventes à la pièce, au mètre ou au kilo, au prix détail ou gros, au comptant ou à crédit, avec facture PDF.
- Recherche d'un article par nom, référence ou code-barres. Le lecteur de codes-barres est facultatif.
- Import de votre liste d'articles depuis Excel, avec le stock de départ.
- Stock calculé à chaque vente et à chaque achat, sur un ou plusieurs magasins, et liste des articles bientôt épuisés.
- Fiche par client : plafond de crédit, paiements partiels, relevé de compte.
- Achats avec coût moyen, marge par article et dette par fournisseur.
- Comptes séparés pour le patron et les vendeurs, et copie automatique des données chaque jour.

Trois modules s'ajoutent si vous en avez besoin : la caisse du jour, les devis avec bons de livraison, et les états financiers (la liasse du Système Minimal de Trésorerie à déposer à l'OTR). Ils sont tous ouverts pendant l'essai.

## Installation

1. Téléchargez LotusQS.zip sur l'ordinateur principal de la quincaillerie, puis faites un clic droit dessus et choisissez « Extraire tout ».
2. Dans le dossier extrait, faites un clic droit sur `installer.ps1`, choisissez « Exécuter avec PowerShell » et acceptez la demande d'administrateur.
3. Ouvrez le raccourci « Lotus QS » sur le bureau.
4. Connectez-vous avec l'identifiant `admin` et le mot de passe `admin`. Le logiciel vous demande aussitôt d'en choisir un nouveau.
5. Dans Paramètres, saisissez le nom de l'entreprise et choisissez le dossier de sauvegarde. Dans Articles et prix, créez vos articles ou importez-les depuis Excel avec leur stock.

Si Windows refuse de lancer le script, ouvrez PowerShell en administrateur dans ce dossier et tapez :

```powershell
powershell -ExecutionPolicy Bypass -File installer.ps1
```

Les autres postes du magasin n'ont rien à installer. Ils ouvrent dans leur navigateur l'adresse affichée à la fin de l'installation. La première fois, le navigateur affiche « connexion non privée », car le certificat est créé par le logiciel : cliquez sur « Paramètres avancés », puis « Continuer ».

Le fichier `LISEZMOI.txt`, dans le dossier, explique aussi les sauvegardes, la restauration et le mot de passe perdu.

## Mise à jour

Téléchargez la nouvelle version et relancez `installer.ps1`. Vos données sont conservées. Les changements de chaque version sont dans les [notes de version](https://github.com/dekopigold/lotusqs-telechargement/releases).

## Prix après l'essai

| Formule | Par mois | Par an | Pour qui |
|---|---|---|---|
| Essentiel | 7 500 FCFA | 75 000 FCFA | Une petite quincaillerie tenue par le patron |
| Pro | 15 000 FCFA | 150 000 FCFA | Avec un ou deux vendeurs. Graphiques, installation chez vous et formation comprises |
| Complet | 21 000 FCFA | 210 000 FCFA | Tout Pro, les trois modules et une visite chaque trimestre |

Seul le PC principal a besoin d'une licence : les autres postes du magasin s'y connectent sans rien payer de plus. Avec la formule Pro, un module coûte 8 000 FCFA, une seule fois.

Pour continuer après 30 jours, ouvrez le menu Licence, copiez le code de l'ordinateur et envoyez-le sur WhatsApp. Vous recevez une clé à coller dans le même menu.

Sans clé, vous pouvez toujours consulter vos données, imprimer les factures et exporter vers Excel. Seuls les nouveaux enregistrements sont bloqués.

## Contact

[WhatsApp : +228 91 51 20 41](https://wa.me/22891512041?text=Bonjour%20Pierre%2C%20je%20vous%20%C3%A9cris%20au%20sujet%20de%20Lotus%20QS.)

Lotus QS est édité par DEKOPI GOLD, à Lomé. Pour un dépôt de ciment, voyez [WOE CS](https://github.com/dekopigold/cimentstock-telechargement).
