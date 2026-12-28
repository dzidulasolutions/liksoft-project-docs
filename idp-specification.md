# Spécification IDP - MVP (version 1, 2026-12-28)

## But
Module branchable sur une application existante, pour lire et vérifier des
documents scannés, photographiés ou au format PDF.

## Parcours
Dépôt, lecture (OCR), catégorie proposée, extraction, contrôles,
correction humaine, validation, résultat disponible par API.

## Périmètre
- Formats : PDF (texte ou scanné), PNG, JPEG ; 10 Mo maximum (configurable)
- Catégories : facture (d'abord), reçu, carte d'identité, autre
- La catégorie proposée et la catégorie confirmée sont conservées séparément
- Les valeurs extraites et les corrections sont conservées séparément

## Vérification
1. Contrôles automatiques : champs manquants, dates, totaux, doublons, expiration
2. Comparaison avec les données de l'application hôte
3. Validation humaine

## Statuts
uploaded, queued, processing, review_required, completed, failed, cancelled

## Authentification
- E-mail et mot de passe haché, jeton de session
- Pas d'inscription publique : le premier compte est créé par un script
- Module isolé, remplaçable par l'authentification de l'application hôte

## Hors périmètre
Certification d'authenticité, détection de falsification, écriture manuscrite
fiable, décisions automatiques sur des personnes.

## Données de test
Documents fictifs ou anonymisés uniquement.
