---
title: Politique de confidentialité — Ferment Station iOS
description: Politique de confidentialité de l'application iOS Ferment Station (Symbiose / Niko Drinks).
---

# Politique de confidentialité — Ferment Station iOS

_Dernière mise à jour : 21 mai 2026_

## 1. Éditeur

L'application Ferment Station est éditée par **Niko Drinks SAS** (Symbiose),
[adresse postale à compléter], France.

Contact : [nicolas@symbiose-kefir.fr](mailto:nicolas@symbiose-kefir.fr)

## 2. À qui s'adresse l'application

Ferment Station est un **outil métier interne** destiné exclusivement aux
salariés et collaborateurs autorisés de Symbiose. Elle n'est pas destinée
au grand public. L'accès est restreint par un compte utilisateur attribué
par l'employeur.

## 3. Données collectées

L'application collecte uniquement les données strictement nécessaires à
son fonctionnement opérationnel :

### Identifiants de connexion
- **Adresse email professionnelle** : utilisée comme identifiant de
  compte. Stockée sur les serveurs Symbiose, jamais partagée.
- **Token d'authentification** : stocké de manière sécurisée dans le
  Keychain iOS, jamais en clair.

### Données métier (traçabilité)
- **Scans de codes-barres / SSCC** : associés à votre compte pour audit
  légal (règlement UE 178/2002 sur la traçabilité alimentaire).
- **Photos d'incidents** : prises volontairement via le sélecteur système
  iOS (PhotosPicker). L'application ne lit jamais votre bibliothèque
  photo entière — seules les photos que vous sélectionnez explicitement
  sont transmises au serveur Symbiose.
- **Horodatage et historique d'actions** : qui a fait quoi quand
  (audit log légal).

### Données techniques
- **Identifiant de l'appareil** : nom du device iOS (ex. "iPhone de
  Jean") pour le suivi des appareils par administrateur.
- **Crashs et erreurs** : envoyés anonymement via Sentry pour
  diagnostic. Échantillonnage à 10 %. Aucune donnée métier dans les
  rapports de crash.

## 4. Ce qu'on ne fait pas

- ❌ Aucun tracking publicitaire
- ❌ Aucun partage de données avec des tiers (hors hébergeur technique
  OVH et Sentry pour le crash reporting)
- ❌ Aucune géolocalisation
- ❌ Aucune lecture de la bibliothèque photo (l'app ne voit que les
  photos sélectionnées explicitement)
- ❌ Aucune collecte de données sur d'autres applications ou sites web
- ❌ Aucune utilisation à des fins de profilage

## 5. Conservation et suppression

- **Données de connexion (email, token)** : conservées tant que votre
  compte est actif. Suppression sur demande à l'administrateur.
- **Données métier (SSCC, scans, photos)** : conservées selon les
  obligations légales de traçabilité alimentaire (minimum 5 ans pour
  certains produits).
- **Crashs Sentry** : conservés 90 jours, puis supprimés.

## 6. Vos droits (RGPD)

Conformément au Règlement Général sur la Protection des Données :
- **Accès** : vous pouvez demander une copie de vos données.
- **Rectification** : vous pouvez corriger vos données inexactes.
- **Suppression** : vous pouvez demander la suppression de votre compte
  (sous réserve des obligations légales de conservation des données de
  traçabilité).
- **Opposition** : vous pouvez vous opposer au crash reporting Sentry
  (désactiver dans les réglages de l'app — feature à venir).

Pour exercer vos droits :
[nicolas@symbiose-kefir.fr](mailto:nicolas@symbiose-kefir.fr)

## 7. Hébergement des données

Les données sont hébergées sur des serveurs OVH en France (zone UE).
Aucun transfert hors UE n'est effectué.

## 8. Sécurité

- Authentification par token (rotation 90 jours)
- Token stocké dans le Keychain iOS (chiffré matériel)
- Toutes les communications en HTTPS/TLS 1.3
- Mot de passe haché côté serveur (bcrypt)
- Sauvegardes quotidiennes de la base de données

## 9. Modifications

Cette politique peut être mise à jour. La version en vigueur est
toujours disponible à l'URL communiquée sur l'App Store / TestFlight.

## 10. Contact

Pour toute question :
[nicolas@symbiose-kefir.fr](mailto:nicolas@symbiose-kefir.fr)
