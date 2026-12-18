# Conformité — Lecteur-musical (Suno Player) — 18/12/2026

Retour arrière : tag `avant-conformite-2026-12`.

## Corrigé
- Police Poppins embarquée (assets/google_fonts, licence OFL) et `GoogleFonts.config.allowRuntimeFetching = false` : plus aucune requête vers Google Fonts à l'exécution. Analyse et test Flutter OK.
- README : logo icons8 hotlinké retiré (Icons8 impose un lien d'attribution et on évite le chargement externe).

## Contrôle
- App Android locale : lit les fichiers audio de l'appareil (READ_MEDIA_AUDIO, service de premier plan) ; aucun compte, aucun réseau applicatif, aucune donnée collectée. Pas de publication store trouvée. Dépôt GitHub PUBLIC, aucun secret.
- Licence « MIT » annoncée dans le README : vérifier qu'un fichier LICENSE existe.

## Avant toute publication sur Google Play
Politique de confidentialité (« aucune donnée collectée ») + fiche Data safety, mentions de l'éditeur (modèle : Conquête), classification d'âge. Non vérifiable ici : l'app est-elle déjà sur Play ? [À COMPLÉTER par Mathieu]. Rien soumis aux stores.

## Déploiement
Aucun (app mobile).
