# Changelog

## Unreleased

## 1.1.0 - 2026-11-30

### Changed

* Compatibilité avec Lizmap Web Client 3.10, 3.8 minimum
* Tests : plugins QGIS Server installés depuis plugins.qgis.org et mis à jour

### Fixed

* Popup des dossiers : message d'erreur au lieu d'une erreur 500 quand l'API netADS n'est pas configurée ou injoignable
* Administration : libellé de l'URL de consultation des dossiers

## 1.0.6 - 2025-12-18

### Added

* Permet l'utilisation de plusieurs id de parcelles dans l'URL, zoomera sur la première
* Depuis Lizmap Web Client 3.9, il faut publier la couche parcelles en WFS pour récupérer les infos et y zoomer

## 1.0.5 - 2025-10-14

### Added

* Correction de la requête qui construit les paramètres transmis à l'API REST
* Amélioration de la détection des retours de l'API REST (code erreur, ...)
* Description des test manuels

## 1.0.4 - 2025-03-13

### Added

* Support Lizmap Web Client 3.9

### Fixed

* Envoie du code JS seulement si le projet `netads` est bien configuré

## 1.0.3 - 2024-08-27

### Added

* Données de tests
* Support Lizmap Web Client 3.8

### Fixed

* Déclaration du paramètre IDU pour redirection après authentification
* Mise à jour de la template HTML de dossier
* Mise à jour de la template HTML de impacts

## 1.0.2 - 2023-11-02

### Fixed

* Correction des paramètres d'obtention de la liste des dossiers
* Utilisation de \Lizmap\Request\Proxy::getRemoteData à la place de curl
* Ajout de tous les champs des dossiers

## 1.0.1 - 2023-10-26

### Added

* Quelques petites corrections typographiques
* Amélioration du formulaire de configuration
* Utilisation du prefix parcellaire pour la recherche d'impacts
* Utilisation du prefix parcellaire pour le zoom sur une parcelle

## 1.0.0 - 2023-09-08

### Added

* Première version du module
