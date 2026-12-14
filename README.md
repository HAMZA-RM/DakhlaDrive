# DakhlaDrive — PRJ-11 (Groupe 11) — Projet complet (fusion)

Module M233 · Pr. LEMNAIZI Walid · EST Dakhla · 2026/2027 — ROUAM Hamza & MOURAGUI Hassan.
Plateforme de location de véhicules, gestion de parc et maintenance (PHP 8 POO, MVC, PDO, MySQL).

## Répartition
| Qui | Quoi | Fichiers principaux |
|---|---|---|
| Hamza | Admin (comptes, véhicules, tarifs/cautions, journal, KPI, rapport CSV), Agent (pièces, validation, contrat, départ, retour, pénalités, caution), socle D1 | `AdminController`, `AgentController`, `models/Contrat.php`, `models/Stats.php`, `app/core/`, `views/admin`, `views/agent` |
| Hassan | Authentification, sessions, RBAC, CSRF, espace Client (inscription, pièces, catalogue AJAX, réservation), espace Maintenance | `AuthController`, `middleware/`, `ClientController`, `MaintenanceController`, `models/{Client,PieceJustificative,Reservation,Maintenance}.php`, `views/{auth,client,maintenance}`, `assets/js/disponibilite.js` |
| Commun | Charte, MLD/SQL, mise en page, (à faire) Chart.js, exports PDF FPDF, tests, soutenance | `database/`, `layouts/main.php`, `assets/css/app.css` |

Documentation par membre : `docs/Partie_Hamza.md`, `docs/Partie_Hassan.md`.

## Installation
1. PHP 8.1+ (`pdo_mysql`) et MySQL/MariaDB.
2. Importer `database/dakhladrive.sql`, adapter `config/config.php`.
3. `cd public && php -S localhost:8000` → http://localhost:8000/index.php?r=auth/login
4. Comptes (mot de passe `Password123!`) : `admin@`, `agent@`, `maintenance@`, `client@dakhladrive.ma`.

## Scénario de test complet
1. Client : déposer pièce d'identité + permis → catalogue, choisir des dates → réserver.
2. Agent : ouvrir la réservation → valider les 2 pièces → valider la réservation → établir le contrat (caution ≥ montant requis) → imprimer.
3. Maintenance : planifier une maintenance sur une autre date ; tenter une date en conflit (refus attendu) ; panne urgente.
4. Agent : « Locations en cours » → Retour (km, carburant, dommages) → caution restituée/retenue.
5. Admin : tableau de bord, rapport CSV, journal.

## Sécurité
Bcrypt, requêtes préparées PDO, `e()` (htmlspecialchars), jeton CSRF sur les POST, régénération d'ID de session, expiration 30 min, limitation des tentatives, RBAC par middleware, upload contrôlé hors dossier public, transactions + `FOR UPDATE` contre les doubles réservations.

## Limites
- Non testé de bout en bout (aucun MySQL disponible à la génération) : vérifié = syntaxe PHP, routage, redirections, refus CSRF/RBAC.
- Exports : CSV + contrat imprimable ; FPDF et Chart.js restent à faire (tâche F1).
- Pénalité de retard (jours × tarif) et retenue de dommages : choix de conception à valider avec l'encadrant.
