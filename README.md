# BM BLACK — Billetterie officielle

Application web et Android de gestion des billets physiques BM BLACK.

## Fonctionnalités
- Génération de lots de 1 à 1 000 billets depuis l'espace administrateur.
- QR code et numéro uniques par billet, enregistrés dans Supabase.
- Impression des billets horizontaux avec talon détachable à droite.
- Contrôle à l'entrée par scan caméra ou saisie du code.
- Un billet validé une première fois est refusé lors d'un nouveau scan.
- Les agents peuvent contrôler les billets ; la génération reste réservée à l'administrateur.

## Catégories de billets
| Catégorie | Couleurs | Prix / mention |
|---|---|---|
| Standard | Noir, blanc, argent | 500 F CFA |
| VIP | Noir, blanc, or | 1 000 F CFA |
| VVIP | Noir et or | SOUS RÉSERVE — sans prix |
| Invitation | Noir, blanc, argent | RÉSERVÉE — sans prix |

## Publication
- Le site est publié avec le workflow GitHub Actions `.github/workflows/pages.yml`.
- L'APK Android est construit avec `.github/workflows/android-apk.yml` à chaque modification de l'application, ou manuellement depuis l'onglet Actions.
- Le déploiement GitHub Pages nécessite que la source Pages du dépôt soit réglée sur **GitHub Actions** dans Settings → Pages.

## Configuration nécessaire
L'application utilise Supabase pour l'authentification, les événements, les comptes agents, les lots, les billets et le contrôle des QR codes. Les clés publiques de connexion sont configurées dans le code de l'application ; les opérations sensibles doivent rester protégées par les fonctions SQL/RPC et les politiques RLS de Supabase.

## Liens du dépôt
- [Application](./index.html)
- [Modèle Standard](./assets/ticket-standard.svg)
- [Modèle VIP](./assets/ticket-vip.svg)
- [Workflow de publication web](./.github/workflows/pages.yml)
- [Workflow de construction APK](./.github/workflows/android-apk.yml)
