# Inventaire des textes utilisateur — erreurs, notifications, communications

Document de référence pour retravailler le copy Plassy (juillet 2026).  
**Périmètre :** messages d’erreur, alertes, toasts, bannières, push, extension de partage, états vides liés à un échec, validations API exposées à l’app.

**Légende :** `alert` · `toast` · `inline` · `push` · `banner` · `api` · `ws` · `share-ext`

**Notes :**

- Pas de fichier i18n centralisé aujourd’hui — les chaînes sont en dur dans le code.
- **Proximité (push)** : texte souvent généré par LLM côté backend ; les chaînes listées sont les **fallbacks** déterministes.
- **Incohérences connues :** tutoiement/vouvoiement (`Passez` vs `Passe`), anglais résiduel (rate limits, carte, partie admin/AI).

---

## 1. Auth & connexion

### Alertes (`plassy-app/app/index.tsx`)

| Titre                       | Message                                                                               |
| --------------------------- | ------------------------------------------------------------------------------------- |
| Impossible d’ouvrir le lien | Réessaie plus tard.                                                                   |
| Trop de tentatives          | `{errorMessage}` ou _Veuillez patienter quelques instants avant de réessayer._        |
| Erreur de connexion         | `{errorMessage}` ou _Une erreur est survenue lors de la connexion avec Google/Apple._ |
| Erreur de connexion         | _Une erreur est survenue. Veuillez réessayer._                                        |

### Messages auth client

| Texte                                                                  | Fichier                                             |
| ---------------------------------------------------------------------- | --------------------------------------------------- |
| Configuration manquante                                                | `lib/auth/auth-oauth.ts`                            |
| Connexion annulée                                                      | `auth-oauth.ts`, `auth-apple.ts`                    |
| Échec de la connexion OAuth                                            | `auth-oauth.ts`                                     |
| Aucun code OAuth reçu                                                  | `auth-oauth.ts`                                     |
| Erreur lors de la connexion OAuth                                      | `auth-oauth.ts`                                     |
| Trop de tentatives de connexion. Veuillez patienter quelques instants. | `auth-oauth.ts`, `auth-apple.ts` (429)              |
| Erreur lors de la connexion                                            | `auth-oauth.ts`, `auth-apple.ts`, `useAuthStore.ts` |
| Token invalide reçu du serveur                                         | `auth-oauth.ts`, `auth-apple.ts`                    |
| Erreur de connexion réseau                                             | `auth-oauth.ts`, `auth-apple.ts`                    |
| Sign In with Apple est disponible sur iOS uniquement.                  | `auth-apple.ts`                                     |
| Sign In with Apple n'est pas disponible sur cet appareil.              | `auth-apple.ts`                                     |
| Réponse Apple incomplète (identity token manquant).                    | `auth-apple.ts`                                     |
| Tu dois être connecté·e.                                               | `lib/api/users.ts` (401)                            |

### API backend (affichées via `errorMessage`)

| Texte                                                         | Fichier                                                                         |
| ------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Compte suspendu                                               | `plassy-backend/src/lib/auth-user-response.ts`, `routes/auth-mobile-session.ts` |
| Too many sign-in attempts. Please try again in a few minutes. | `middleware/rate-limit.ts` (OAuth)                                              |
| Too many authentication attempts…                             | `rate-limit.ts` (auth)                                                          |

---

## 2. Onboarding

| Texte                                                                                                                                  | Contexte         | Fichier                                                  |
| -------------------------------------------------------------------------------------------------------------------------------------- | ---------------- | -------------------------------------------------------- |
| **Bravo ! 🎉** / _Tu as réussi à partager un contenu. Connecte-toi pour voir ton lieu apparaître sur la carte._ — bouton **Continuer** | alert            | `features/onboarding/hooks/useOnboardingShareSuccess.ts` |
| Récupération du lien… / Extraction des données… / Données récupérées / Ajout du lieu sur la carte…                                     | simulation share | `lib/share/share-onboarding-simulation.tsx`              |
| Analyse en cours…                                                                                                                      | titre simulation | idem                                                     |

---

## 3. Lieux & import de liens

### Alertes

| Titre               | Message                                                             | Boutons            |
| ------------------- | ------------------------------------------------------------------- | ------------------ |
| Supprimer les lieux | Êtes-vous sûr de vouloir supprimer N lieu(x) de votre liste ?       | Annuler, Supprimer |
| Erreur              | Impossible de supprimer les lieux sélectionnés. Réessaie plus tard. | —                  |

Fichier : `features/places/components/PlacesList.tsx`

### Toast

| Message                                    | Fichier                                 |
| ------------------------------------------ | --------------------------------------- |
| Impossible de charger les détails du lieu. | `features/places/screens/MapScreen.tsx` |

### Bannière lien (`LinkLoadBanner.tsx`)

| État    | Texte défaut                                                              |
| ------- | ------------------------------------------------------------------------- |
| loading | _(message passé par le parent — souvent « Analyse du lien en cours... »)_ |
| success | Lieu ajouté !                                                             |
| error   | L'ajout du lieu a échoué.                                                 |

### Bottom sheet & traitement lien

| Texte                                                            | Fichier                                                        |
| ---------------------------------------------------------------- | -------------------------------------------------------------- |
| Collez votre lien TikTok, Instagram...                           | `LinkBottomSheet.tsx` (placeholder)                            |
| Impossible de lancer l'analyse du lien.                          | `LinkBottomSheet.tsx`, `useLinkProcessing.ts`                  |
| Une erreur est survenue lors de l'analyse du lien.               | `LinkBottomSheet.tsx`, `MapScreen.tsx`, `useLinkProcessing.ts` |
| Impossible de lancer l'analyse du lien partagé.                  | `useLinkProcessing.ts`                                         |
| Ce lien ne contient aucun lieu exploitable.                      | `useLinkProcessing.ts`                                         |
| Lien non valide. Utilise un lien TikTok ou Instagram en https:// | `lib/api/links.ts`                                             |
| Réponse serveur inattendue.                                      | `lib/api/links.ts`                                             |

### États vides (lieux)

| Titre                                                         | Sous-titre                                         |
| ------------------------------------------------------------- | -------------------------------------------------- |
| Aucun lieu sauvegardé                                         | Ajoutez un lien TikTok ou Instagram pour commencer |
| Aucun lieu sauvegardé                                         | Ajoutez d'abord des lieux depuis la carte…         |
| Aucune collection disponible. Créez-en une dans Bibliothèque. | `PlaceCollectionsModal.tsx`                        |

### Erreur chargement liste

| Texte  | Fichier                                                      |
| ------ | ------------------------------------------------------------ |
| Erreur | `features/places/hooks/usePlaces.ts` (message erreur réseau) |

### Limite 10 lieux (gratuit)

| Texte                                                                    | Source                                    |
| ------------------------------------------------------------------------ | ----------------------------------------- |
| Limite de 10 lieux atteinte avec le compte gratuit. Passez à Plassy Pro… | `plassy-backend/src/lib/place-limit.ts`   |
| Limite de 10 lieux… Passe à Plassy Pro…                                  | `plassy-app/lib/api/place-limit-error.ts` |

### Push import lieu (`place-import-push.service.ts`)

| Titre                | Corps (exemples)                                                        |
| -------------------- | ----------------------------------------------------------------------- |
| Lieux ajoutés        | `{n} lieux ajoutés !` (+ _Passe à Pro pour en ajouter plus._ si limite) |
| Lieu ajouté          | `{nom} ajouté dans {ville} !` / `{nom} ajouté !`                        |
| Ajout de lieu échoué | Aucun lieu n'a pu être ajouté depuis votre note.                        |
| Ajout de lieu échoué | Aucun lieu n'a pu être ajouté depuis cette vidéo.                       |
| Ajout de lieu échoué | Aucun lieu détecté dans cette vidéo.                                    |
| Ajout de lieu échoué | `{erreur tronquée 120 car}`                                             |

### API tâches / import (backend)

| Texte                                                                      |
| -------------------------------------------------------------------------- |
| Connecte-toi pour importer une note (lieux ajoutés à ton compte).          |
| Connecte-toi pour importer un lien.                                        |
| Le lien fourni n'est pas une URL valide.                                   |
| Une erreur est survenue lors de la création de la tâche.                   |
| Tâche introuvable. / Tâche expirée.                                        |
| Erreur lors du traitement de la tâche / Erreur lors de l'import de la note |
| Too many scraping requests. Please try again in an hour.                   |

### Validation contracts (`plassy-contracts`)

| Texte                                                   |
| ------------------------------------------------------- |
| Le lien fourni n'est pas une URL valide.                |
| URL trop longue (max 2048 caractères).                  |
| Seules les URLs HTTPS sont acceptées.                   |
| Texte vide. / Note trop longue (max 50 000 caractères). |

### Carte (peu exposé)

| Texte                        | Fichier                           |
| ---------------------------- | --------------------------------- |
| Location permission denied   | `features/places/hooks/useMap.ts` |
| Unable to get your location. | idem                              |

---

## 4. Extension de partage (`index.share.tsx`)

### Titres d’écran

| Phase          | Titre                   |
| -------------- | ----------------------- |
| loading (note) | Import de la note…      |
| loading (lien) | Analyse en cours…       |
| success (note) | Note reçue !            |
| success (lien) | Lien reçu !             |
| limit          | Limite atteinte         |
| unsupported    | Partage non supporté    |
| error          | Une erreur est survenue |

### Corps de message

| Texte                                                                                                              |
| ------------------------------------------------------------------------------------------------------------------ |
| Partage une note (liste de lieux) ou un lien TikTok / Instagram.                                                   |
| Ta note est bien partie.\nLes lieux trouvés seront ajoutés quand tu ouvriras l'app (cela peut prendre une minute). |
| Connecte-toi dans l'app plassy puis réessaie.                                                                      |
| `{message limite}` + \n\nOuvre Plassy pour passer à Pro et continuer à ajouter des lieux.                          |
| Connecte-toi dans plassy pour importer une note.                                                                   |
| Impossible d'envoyer la note. Vérifie ta connexion et réessaie.                                                    |
| Partage une note… ou un lien TikTok / Instagram depuis l'app Notes ou Safari.                                      |
| Plassy n'accepte que les liens TikTok et Instagram… Tu peux aussi partager une note…                               |
| Ton lien a bien été envoyé.\nIl sera dans ta liste quand tu ouvriras l'app.                                        |
| Connecte-toi dans l'app Plassy puis réessaie.                                                                      |
| Ce lien TikTok ou Instagram n'a pas pu être lu. Réessaie depuis le bouton Partager de l'app.                       |
| Connecte-toi dans l'app Plassy pour partager un lien.                                                              |
| Le serveur met trop de temps à répondre. Réessaie dans un instant.                                                 |
| Impossible d'envoyer le lien. Vérifie ta connexion et réessaie.                                                    |

### Boutons

| Contexte | Libellé |
| -------- | ------- |
| succès   | Parfait |
| autre    | OK      |

---

## 5. Social & amis

### Alertes

| Titre             | Message                                              | Boutons          |
| ----------------- | ---------------------------------------------------- | ---------------- |
| Demande envoyée   | Ta demande d'amitié a été envoyée à {name}.          | —                |
| Erreur            | `{API}` ou Impossible d'envoyer la demande.          | —                |
| Erreur            | Impossible d'envoyer la demande. Réessaie plus tard. | —                |
| Retirer cet ami ? | {name} ne sera plus dans ta liste d'amis.            | Annuler, Retirer |

Fichiers : `AddFriendModal.tsx`, `FriendsTab.tsx`, `FriendProfileScreen.tsx`

### Inline

| Texte                                                                 |
| --------------------------------------------------------------------- |
| Rechercher par pseudo (min. 3 caractères)                             |
| Aucun utilisateur trouvé pour « {query} ».                            |
| Pas encore d'amis (+ sous-titre)                                      |
| Impossible de charger la liste pour le moment. — bouton **Réessayer** |
| Aucune demande en attente                                             |

### Push & centre de notifications

| Titre                   | Corps                                |
| ----------------------- | ------------------------------------ |
| Nouvelle demande d'amis | {name} t'a envoyé une demande d'amis |
| Demande acceptée        | {name} a accepté ta demande d'amis   |

Fichier : `friend-request-notification.service.ts`

### API amis (backend → modal)

| Texte                                                                       |
| --------------------------------------------------------------------------- |
| Vous ne pouvez pas vous ajouter vous-même                                   |
| Utilisateur non trouvé                                                      |
| Vous êtes déjà amis / Une demande est déjà en cours / Action impossible     |
| Demande non trouvée / Cette demande a déjà été traitée / Amitié non trouvée |
| Trop de demandes d'amis envoyées. Réessayez plus tard.                      |

---

## 6. Profil

### Alertes

| Titre                     | Message                                                                       |
| ------------------------- | ----------------------------------------------------------------------------- |
| Nom invalide              | Indique au moins un caractère.                                                |
| Nom trop long             | 32 caractères maximum.                                                        |
| Caractère interdit        | Le symbole # ne peut pas faire partie du nom.                                 |
| Nom indisponible / Erreur | `{serveur}`                                                                   |
| Accès refusé              | Autorise l'accès à la photothèque…                                            |
| Erreur                    | Impossible d'ouvrir la photothèque. Réinstalle l'app si le problème persiste. |
| Erreur                    | Impossible d'ouvrir ce lien.                                                  |

### Toast

| Pseudo copié |

### Fallbacks API (`lib/api/users.ts`)

| Impossible de mettre à jour le nom. / le profil. / la photo. |
| Réponse serveur inattendue. / Erreur réseau. |

### API profil backend (extraits)

| Lien TikTok/Instagram invalide · Image trop volumineuse / invalide / format non supporté |
| Impossible d'enregistrer la photo. Réessaie plus tard. |
| Le pseudo « … » est déjà pris… |
| Recherche trop courte (min 3 caractères) / trop longue |
| Trop de recherches / changements de photo / modifications de profil / changements de pseudo… |

### Validation contracts users

| Le nom est requis · 32 caractères maximum · 280 caractères maximum · Liens trop longs |

---

## 7. Paramètres

| Titre                       | Message                                                                              | Boutons                        |
| --------------------------- | ------------------------------------------------------------------------------------ | ------------------------------ |
| Impossible d’ouvrir le lien | Réessaie plus tard.                                                                  | —                              |
| Déconnexion                 | Tu seras déconnecté·e sur cet appareil.                                              | Annuler, Déconnexion           |
| E-mail                      | `{SUPPORT_EMAIL}`                                                                    | —                              |
| Localisation requise        | _Active la localisation « Toujours »…_ ou _Plassy a besoin d'accéder à ta position…_ | Plus tard, Ouvrir les réglages |

Fichier : `features/settings/screens/SettingsScreen.tsx`

---

## 8. Abonnement (Plassy Pro)

| Texte                                                                                             | Contexte                                                   |
| ------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| Connexion / Connecte-toi pour souscrire à Plassy Pro.                                             | alert iOS                                                  |
| Plassy Pro / Les offres ne sont pas disponibles…                                                  | alert                                                      |
| Plassy Pro / Les achats intégrés sont pour l’instant disponibles sur iOS…                         | alert Android                                              |
| App Store / Achat impossible                                                                      | alert IAP                                                  |
| Signature de transaction manquante… / Le serveur n'a pas pu valider l'achat… / Erreur après achat | IAP                                                        |
| Boutique indisponible / Impossible de charger les offres App Store.                               | inline                                                     |
| Libellés plans, prix, CTA                                                                         | `features/subscription/plans.ts`, `PlanUpgradeScreen*.tsx` |

Messages IAP serveur (mix FR/EN) : `ios-iap-grant.service.ts`

---

## 9. Collections

| Titre                   | Message            | Boutons            |
| ----------------------- | ------------------ | ------------------ |
| Supprimer la collection | Êtes-vous sûr…     | Annuler, Supprimer |
| Quitter la collection   | Tu ne verras plus… | Annuler, Quitter   |

États vides : **Aucune collection**, **Aucun lieu dans cette collection**, etc.  
Rôles partage : _Lecteur_, _Contributeur_, _Éditeur_, _Co-propriétaire_ — `collectionShareRoles.ts`

---

## 10. IA (chat)

| Texte                                                                                               | Contexte                        |
| --------------------------------------------------------------------------------------------------- | ------------------------------- |
| Désolé, une erreur est survenue: {message}                                                          | bulle chat                      |
| Calendrier / Impossible d'ouvrir le calendrier.                                                     | alert                           |
| Aucune activité dans ce plan. / Accès au calendrier refusé. / Aucun calendrier disponible…          | `calendar-export.ts`            |
| Impossible d'envoyer auth via WebSocket / Erreur serveur WebSocket / Erreur de connexion WebSocket… | `lib/api/ai.ts`                 |
| Erreur lors du traitement AI / Too many AI requests…                                                | backend `ai-chat.routes.ts`, WS |

---

## 11. Proximité

### Local (app) — `lib/proximity/notify.ts`

| Élément                | Texte                                                                         |
| ---------------------- | ----------------------------------------------------------------------------- |
| Canal Android          | Lieux à proximité                                                             |
| Actions                | Voir / Pas maintenant                                                         |
| Fallback lieu sans nom | un lieu que tu voulais tester                                                 |
| Titre (avec contexte)  | {nom}, ça te tente ?                                                          |
| Titre (sans)           | Tu passes près de {nom}                                                       |
| Corps                  | Tu y es à {n} min à pied — tu voulais le découvrir. Envie d'y faire un tour ? |

### Backend fallback — `proximity-copy.service.ts`

Même logique que l’app (+ prompt LLM pour variantes en prod).

### API

| Trop d'événements de proximité… / Trop de retours envoyés… |
| Une erreur est survenue lors du traitement de l'alerte |

---

## 12. Centre de notifications (app)

| Texte                                                                           |
| ------------------------------------------------------------------------------- |
| Notifications / Tout lire                                                       |
| À l'instant / Il y a X min / Il y a X h                                         |
| Aucune notification / Les demandes d'amitié et autres alertes apparaîtront ici. |

_(Titres/corps des items = données persistées backend, voir §5 et §3 push.)_

---

## 13. Erreur globale (crash UI)

| Titre                         | Sous-titre                                                                 | Bouton    |
| ----------------------------- | -------------------------------------------------------------------------- | --------- |
| Quelque chose s'est mal passé | Une erreur inattendue est survenue. Réessayez ou redémarrez l'application. | Réessayer |

Fichier : `components/common/ErrorBoundary.tsx`

---

## 14. Admin (app)

| Texte                                                                  |
| ---------------------------------------------------------------------- |
| Erreur + messages abonnement/suppression (403/401/404)                 |
| Action impossible / Tu ne peux pas bannir/supprimer ton propre compte. |
| Bannir cet utilisateur ? — Annuler, Bannir                             |
| Supprimer ce compte ? (long message) — Annuler, Supprimer              |
| Relancé / Le job a été remis en queue.                                 |
| Aucun utilisateur / Aucun utilisateur trouvé                           |
| Impossible de charger les statistiques. / les métriques IA.            |
| Trop de requêtes admin…                                                |

---

## 15. Générique réseau & API

| Texte                                                      | Source                 |
| ---------------------------------------------------------- | ---------------------- |
| Validation error                                           | backend validation 400 |
| Too many requests… / Service temporarily unavailable…      | rate-limit             |
| Not Found / Internal server error                          | routes diverses        |
| Format JSON invalide / Tâche introuvable. / Erreur interne | task WS                |
| Token invalide / Erreur interne                            | user-events WS         |

---

## Mécanismes UI récapitulatif

| Mécanisme                           | Usages principaux                                              |
| ----------------------------------- | -------------------------------------------------------------- |
| `Alert.alert`                       | Auth, profil, social, lieux, collections, settings, admin, IAP |
| Toast (`showSuccess` / `showError`) | Pseudo copié, détails lieu carte                               |
| `LinkLoadBanner`                    | Succès/échec import lien in-app                                |
| Push Expo                           | Import lieux, amis, proximité                                  |
| Extension share                     | Flux note/lien hors app                                        |

---

_Généré pour la relecture copy — mettre à jour ce fichier quand les chaînes changent._
