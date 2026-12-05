# Dima Labes · ديما لاباس — HackNHeal 2026, Track 2 (diabète de type 2 et prédiabète)

> Slogan : **ديما لاباس… صحتك كل يوم**. Logo : déposez `logo.png` (carré, fond transparent) dans `frontend/public/` ; sans fichier, un pictogramme s'affiche. Le nom de projet interne (dossiers, compte admin `admin@glycosuivi.tn`) est inchangé pour ne pas casser les comptes existants.

Application web de suivi pour patients diabétiques de type 2 et prédiabétiques, avec un espace médecin.
Stack : **MongoDB + Express + React + Node (MERN)**.

> Toutes les données sont **fictives**. L'application ne pose aucun diagnostic, ne prescrit pas et
> **ne calcule ni n'ajuste aucune dose** : le médecin saisit la prescription, l'application la rappelle.

---

## 1. Architecture globale

```
glycosuivi/
├── README.md
├── backend/                          ← livré dans cette étape
│   ├── package.json
│   ├── .env.example
│   ├── contract/
│   │   ├── API_CONTRACT.md           contrat exact des requêtes et réponses (référence du frontend)
│   │   └── requests.examples.json    exemples testés contre la validation
│   ├── scripts/
│   │   └── reset-db.js               efface toute la base : npm run reset-db -- --confirm
│   ├── tests/
│   │   ├── services.test.js          tests de la logique métier (node:test)
│   │   ├── catalog.test.js           cohérence du catalogue de plats
│   │   └── contract.test.js          exemples du contrat validés par les schémas zod
│   └── src/
│       ├── server.js                 démarrage (connexion MongoDB + écoute HTTP)
│       ├── app.js                    Express : sécurité, routes, erreurs
│       ├── config/
│       │   ├── env.js                variables d'environnement
│       │   ├── db.js                 connexion Mongoose
│       │   ├── constants.js          énumérations (rôles, statuts, croyances, sites d'injection…)
│       │   └── clinical.js           seuils cliniques + sources (ADA, OMS, IDF, CDC)
│       ├── models/                   schémas Mongoose
│       │   ├── User.js
│       │   ├── PatientProfile.js     (prescriptions, croyances, cibles, consignes…)
│       │   ├── DailyLog.js           (journal quotidien : étapes a, b, c)
│       │   ├── Meal.js
│       │   └── EducationProgress.js
│       ├── middleware/
│       │   ├── auth.js               verifyToken, requireRole, loadOwnProfile, loadDoctorPatient
│       │   ├── validate.js           validation zod
│       │   └── error.js
│       ├── validators/schemas.js     schémas zod de toutes les requêtes
│       ├── content/
│       │   ├── education.js          modules 1, 2, 3, prévention, Ramadan + scénarios
│       │   ├── discussionCards.js    fiches validées pour le module médecin
│       │   └── meals.catalog.js      catalogue de référence des 25 plats
│       ├── services/                 logique métier PURE (testable sans base)
│       │   ├── glycemia.service.js           unités, plausibilité, seuils ADA, règle 15-15
│       │   ├── schedule.service.js           prises du jour, rappels, rotation des sites
│       │   ├── stepper.service.js            validation bloquante a → b → c
│       │   ├── recommendation.service.js     IA 1 : top 5 des repas, explicable
│       │   ├── discussion.service.js         IA 2 : fiche de discussion (« persuasion »)
│       │   ├── dashboard.service.js          IA 3 : bilan mensuel + détection de motifs
│       │   └── dailyLog.repository.js        accès MongoDB aux journaux
│       ├── controllers/              auth, doctor, patient, meal, education
│       ├── routes/                   *.routes.js
│       └── utils/                    dates (fuseau Africa/Tunis), http
│
└── frontend/                         React 18 + Vite + Tailwind + React Router 6 + Axios + Recharts + Lucide
    ├── package.json · vite.config.js · tailwind.config.js · postcss.config.js · .env.example · index.html
    └── src/
        ├── main.jsx · App.jsx · index.css     routes protégées par rôle (doctor / patient)
        ├── api/
        │   ├── client.js                 instance Axios, jeton JWT, 401 → déconnexion globale
        │   └── endpoints.js              TOUS les appels HTTP, conformes à API_CONTRACT.md
        ├── context/
        │   ├── MetaContext.jsx           charge GET /api/meta + /api/sources au démarrage (aucune enum en dur)
        │   ├── AuthContext.jsx           session, profil patient
        │   └── ReminderContext.jsx       interrogation de /me/reminders toutes les 60 s + notifications
        ├── utils/
        │   ├── payloads.js               construction des corps de requêtes (testée contre les schémas backend)
        │   ├── errors.js                 400 par champ, 422 glycémie / étape incomplète, réseau
        │   ├── format.js                 g/L, « — » pour null, dates Africa/Tunis
        │   └── labels.js                 libellés français des valeurs d'énumération
        ├── components/
        │   ├── ui/                       Button, Alert, ApiErrorAlert, champs, Modal, Tabs, Badge…
        │   ├── layout/                   AppShell (menu + pied de page), ProtectedRoute, ReminderBanner, ChangePasswordModal
        │   ├── patient/                  StepValidation, GlucoseFeedback, IntakeItem, PlateGuide, ScenarioCard
        │   └── doctor/                   Charts (Recharts), PrescriptionFields
        └── pages/
            ├── LoginPage.jsx             connexion (aucune inscription libre)
            ├── patient/                  TodayPage + steps/ (A diabétique, A prédiabétique, B, C), Education, Module, Profile
            └── doctor/                   Patients, NewPatient, PatientDetail + tabs/ (Dashboard, Discussion, Treatment, Profile)
```

**Principe de conception.** Toute la logique médicale est dans `src/services/` sous forme de fonctions pures,
testées sans base de données. Les contrôleurs ne font que charger les données, appeler un service et répondre.
C'est ce qui permet de prouver au jury que chaque règle est vérifiable (`npm test`).

---

## 2. Démarrage

Prérequis : Node 18 ou plus, MongoDB local (ou MongoDB Atlas). Deux terminaux.

**Terminal 1 — API**

```bash
cd backend
copy .env.example .env        # puis remplacez JWT_SECRET (macOS/Linux : cp)
npm install
npm test                      # 33 tests
npm run dev                   # API sur http://localhost:5000
```

Au premier démarrage, le serveur crée automatiquement :
- **l'administrateur principal** (seul compte créé automatiquement, aucun médecin ni patient) ;
- **le catalogue de référence des 25 plats**, s'il est vide (valeurs nutritionnelles à valider).

**Terminal 2 — interface**

```bash
cd frontend
copy .env.example .env        # VITE_API_URL=http://localhost:5000/api
npm install
npm run dev                   # http://localhost:5173
```

### Compte administrateur

| E-mail | Mot de passe initial |
| --- | --- |
| `admin@glycosuivi.tn` | `GlycoSuivi#Admin2026` |

Ces valeurs sont dans `backend/src/config/env.js` et peuvent être remplacées par `ADMIN_EMAIL` / `ADMIN_PASSWORD` dans `backend/.env`.
**Le mot de passe doit être changé à la première connexion** : il est visible dans le code source (et donc sur GitHub).
Un redémarrage du serveur ne le réinitialise jamais.

### Repartir d'une base vide

Pour effacer toutes les données (par exemple les anciennes données de démonstration) :

```bash
cd backend
npm run reset-db -- --confirm
npm run dev                   # l'administrateur et le catalogue sont recréés
```

## 3. API

**Référence détaillée des corps de requêtes et réponses : [`backend/contract/API_CONTRACT.md`](backend/contract/API_CONTRACT.md).**
Les énumérations sont servies par `GET /api/meta` : le frontend les lit au lieu de les recopier.

Toutes les routes (sauf `/api/health`, `/api/sources`, `/api/meta`, `/api/auth/login`) exigent `Authorization: Bearer <jeton>`.

### Authentification
| Méthode | Route | Rôle | Description |
| --- | --- | --- | --- |
| POST | /api/auth/login | — | Connexion (10 essais / 15 min / IP) |
| GET | /api/auth/me | tous | Utilisateur connecté |
| POST | /api/auth/change-password | tous | Changer le mot de passe |

### Médecin (`/api/doctor`) — un médecin ne voit que **ses** patients
| Méthode | Route | Description |
| --- | --- | --- |
| GET | /patients | Liste + nombre de points à revoir du mois |
| POST | /patients | Créer un patient (compte + fiche + prescriptions), renvoie un mot de passe provisoire |
| GET / PATCH | /patients/:patientId | Lire / modifier la fiche (littératie, croyances, cibles, consignes…) |
| POST | /patients/:patientId/prescriptions | Ajouter une prescription |
| PATCH | /patients/:patientId/prescriptions/:prescriptionId | Modifier / arrêter (`active: false`) |
| POST | /patients/:patientId/labs | Ajouter un résultat (HbA1c, glycémie à jeun…) |
| GET | /patients/:patientId/discussion-brief | **Fiche de discussion** adaptée au patient |
| POST | /patients/:patientId/discussion-brief/approve | (inutilisé par l’interface : la fiche est dite oralement par le médecin) |
| GET | /patients/:patientId/dashboard?month=YYYY-MM | **Bilan mensuel** + motifs + points à revoir |
| GET | /patients/:patientId/logs?from=&to= | Journaux bruts |

### Patient (`/api/me`) — uniquement ses propres données
| Méthode | Route | Étape | Description |
| --- | --- | --- | --- |
| GET | /profile | — | Profil, plan de prise en pictogrammes |
| GET | /today | — | Journal du jour, état du stepper, rappels, site d'injection suggéré |
| GET | /reminders | — | Rappels de prise dus (le frontend affiche la notification) |
| POST | /today/glucose | a | Glycémie + contexte obligatoire → classement + conduite à tenir |
| PATCH | /today/intakes/:intakeId | a | Prise `taken` / `missed` (+ site si injection) |
| PUT | /today/weight | a | Poids (prédiabète) |
| PUT | /today/foot-check | a | Inspection des pieds faite |
| PUT | /today/activity | b | `walk30` / `none` / `intense` |
| POST | /today/meals | c | Repas pris + méthode de l'assiette respectée ou non |
| POST | /today/steps/:step/validate | a, b, c | **Validation bloquante** (422 + liste de ce qui manque) |
| GET | /messages | — | (inutilisé par l’interface) |
| PATCH | /preferences | — | Préférences alimentaires |

### Repas et éducation
| Méthode | Route | Rôle | Description |
| --- | --- | --- | --- |
| GET | /api/meals/plan?mealType=lunch&tastes=spicy&wishes=poisson | patient | **5 repas Ciqual** adaptés aux objectifs et à la glycémie (voir section 10) |
| GET | /api/meals/recommendations?mealType=lunch&tastes=spicy,salty | patient | **Top 5** expliqué |
| GET | /api/meals | tous | Catalogue |
| POST | /api/meals | médecin | Ajouter un plat (brouillon) |
| POST | /api/meals/:mealId/validate | médecin | Marquer la composition comme validée |
| GET | /api/education/modules | patient | Modules visibles (**Module 2 seulement si injection**) |
| GET | /api/education/modules/:moduleId | patient | Leçons + scénarios (sans les réponses) |
| POST | /api/education/modules/:moduleId/lessons/:lessonId/complete | patient | Leçon terminée |
| POST | /api/education/modules/:moduleId/scenarios/:scenarioId/answer | patient | Réponse → correct / incorrect / dangereux + explication |

---

## 4. Les trois briques d'IA (vérifiables)

| Brique | Fichier | Méthode | Garde-fous |
| --- | --- | --- | --- |
| 1. Recommandeur de repas | `recommendation.service.js` | Filtres durs (consignes du médecin, sel si HTA ou maladie rénale, sucres ajoutés si diabète) puis score = 0,55 × similarité cosinus des goûts + 0,30 × conformité à l'assiette ADA + 0,10 × plat familial + 0,05 × plat validé | Chaque résultat donne ses raisons, son score détaillé et les plats exclus par motif |
| 2. Communication adaptée (« persuasion ») | `discussion.service.js` | Sélection de fiches validées selon les objectifs du médecin, le statut, les croyances ; variante choisie selon la littératie ; signature selon la confiance envers l'IA | Aucun texte libre généré ; rien n'est visible par le patient avant approbation ; `numbersAddedBy()` bloque un chiffre ajouté si un LLM est branché plus tard |
| 3. Détection de motifs | `dashboard.service.js` | Règles + statistiques : hypos récurrentes au même créneau de 3 h, oublis plus fréquents le week-end, activité intense suivie d'une hypo | Chaque point à revoir porte ses mesures justificatives ; libellé « à revoir », jamais « diagnostic » |

---

## 5. Sécurité et conformité

- Mots de passe hachés (bcrypt, coût 12), JWT signé, rôle relu en base à chaque requête.
- RBAC : `requireRole('doctor')`, `requireRole('patient')` ; accès d'un médecin limité à ses patients (404 sinon, sans fuite d'information).
- Validation zod de chaque requête, en-têtes Helmet, limite de taille JSON, limitation des tentatives de connexion.
- Glycémie : contexte obligatoire, valeurs hors 20–600 mg/dL refusées (422), seuils ADA d'hypoglycémie.
- Oubli de prise : aucune dose de rattrapage proposée ; consigne du médecin ou renvoi au pharmacien.
- Données fictives uniquement (loi organique n° 2004-63).

## 6. À valider par l'équipe avant la mise en service

- Valeurs nutritionnelles et compositions d'assiette des 25 plats (statut `draft`) : table de composition tunisienne (INNTA).
- Équivalents locaux de 15 g de sucre rapide (`config/clinical.js`).
- Relecture médicale des fiches (`content/discussionCards.js`) et des modules (`content/education.js`), puis traduction en darija.
- Numéro d'urgence affiché (SAMU 190).

## 7. Frontend : points de conformité

| Exigence | Où |
| --- | --- |
| Corps de requêtes champ pour champ | `src/utils/payloads.js`, vérifié par `backend/tests/frontend-payloads.test.js` |
| Aucune énumération en dur | listes lues dans `GET /api/meta` (`MetaContext`) ; `labels.js` ne fait que traduire l'affichage |
| 401 → déconnexion et `/login` | `api/client.js` + `AuthContext` |
| 400 par champ, 422 glycémie, 422 étape incomplète | `utils/errors.js` + `ApiErrorAlert` |
| `null` → « — » | `utils/format.js` (`pct`, `num`, `signed`) |
| Glycémie stockée en mg/dL, affichée en g/L | `gL()` ; saisie en g/L, mg/dL ou mmol/L |
| Rappels de prise | `ReminderContext` : interrogation toutes les 60 s, bannière + Notification API ; **limite : onglet ouvert** |
| Lecture audio des leçons | `ModulePage` (Web Speech API, voix française du système) |

## 8. Comptes et rôles

Chaîne d'accès fermée : **aucune inscription libre**, aucune page interne sans connexion.

| Rôle | Qui crée le compte | Ce qu'il peut faire |
| --- | --- | --- |
| **Administrateur** (unique) | Le serveur, au premier démarrage (identifiants de `src/config/env.js`) | Créer les comptes médecins après vérification de l'inscription à l'Ordre, les désactiver, réinitialiser leur mot de passe, transférer leurs patients, consulter le journal d'audit. **Aucun accès aux données médicales.** |
| **Médecin** | L'administrateur (e-mail + mot de passe qu'il définit ou qui est généré) | Créer **ses** patients, prescrire, suivre, approuver les messages, réinitialiser le mot de passe d'un patient. Ne voit que ses propres patients. |
| **Patient** | Son médecin (e-mail + mot de passe) | Parcours quotidien adapté à son profil (diabète ou prédiabète), éducation, messages approuvés |

- Chaque compte créé reçoit un mot de passe **à changer à la première connexion**.
- Un compte désactivé est déconnecté immédiatement.
- Toutes les actions sur les comptes sont tracées dans le **journal d'audit** (sans mot de passe ni donnée médicale).

Pour une mise en production réelle, il faudrait encore : un hébergement en HTTPS, un `JWT_SECRET` long, des sauvegardes de la base, et les démarches de protection des données personnelles prévues par la loi tunisienne (loi organique n° 2004-63) auprès de l'autorité compétente.

## 9. Assistant de communication (Gemini)

Dans **Fiche patient > Aide à l'entretien**, le bouton « Proposer des arguments pour ce patient » demande à Gemini comment présenter **vos** conseils à ce patient : approche, phrase d'ouverture, arguments, questions ouvertes, formulations à éviter.

**Activer l'assistant :**
1. Créez une clé gratuite sur [Google AI Studio](https://aistudio.google.com/app/apikey), avec un compte Google.
2. Dans `backend/.env` : `GEMINI_API_KEY=votre_clé`. Dans `GEMINI_MODEL`, indiquez un modèle « Flash » marqué « Free of charge » dans AI Studio.
3. Redémarrez le backend (`npm run dev`).

**Garde-fous** (`src/services/communicationAssistant.service.js`, testés dans `tests/ai-assistant.test.js`) :
- **Données envoyées** : tranche d'âge, statut, type de traitement (comprimés / injection), littératie, langue, croyances, objectifs du médecin et fiches validées. **Jamais** de nom, e-mail, code dossier, date de naissance, nom de médicament, dose ni résultat biologique. Le médecin voit exactement ce qui a été envoyé.
- **Sortie imposée** par un schéma JSON. Chaque argument doit citer une fiche validée (ADA/OMS/IDF).
- **Filtrage automatique** de tout ce qui contient un chiffre absent des fiches, une dose, une consigne de traitement, un nom de médicament ou un diagnostic. Les éléments retirés sont affichés avec leur raison.
- Réservé au médecin, aucun envoi au patient. Chaque utilisation est tracée dans le journal d'audit.
- Sans clé, l'assistant est simplement désactivé : la fiche de discussion à base de règles continue de fonctionner.

Avec l'offre gratuite, Google peut utiliser les contenus envoyés pour améliorer ses produits. C'est l'une des raisons pour lesquelles aucune donnée d'identité n'est transmise.

## 10. Plan de 5 repas à partir de la table Ciqual (Anses)

**Source des données :** table de composition nutritionnelle **Ciqual** de l'Anses (Agence nationale de sécurité sanitaire, France) : environ 3 400 aliments, valeurs pour 100 g (glucides, sucres, fibres, protéines, sel…). Elle est publique, gratuite et vérifiable : https://ciqual.anses.fr

### Importer la table (une seule fois)
1. Ouvrir https://ciqual.anses.fr/#/cms/download/node/20 et télécharger la **table Ciqual complète au format Excel**.
2. L'ouvrir dans Excel → *Fichier* → *Enregistrer sous* → type **CSV UTF-8 (délimité par des virgules)**.
3. Dans le terminal :
   ```bash
   cd backend
   npm run import-ciqual -- "C:\chemin\vers\Table Ciqual 2025.csv" --version "Ciqual 2025"
   ```
   Le script affiche le nombre d'aliments retenus par catégorie (légumes, féculents, poissons…) et ceux écartés (boissons sucrées, confiseries, plats industriels, charcuterie…).
4. Redémarrer le backend. Tant que la table n'est pas importée, l'écran « Alimentation » utilise l'ancien catalogue de plats.

### Fonctionnement (qui fait quoi)
| Étape | Qui | Détail |
|---|---|---|
| 1. Filtrer la base | **Code (règles)** | retire les aliments incompatibles : charcuterie, sucres > 10 g/100 g pour féculents et laitages, fruits très sucrés, sel > 400 mg sodium/100 g si consigne « sel réduit », viande si végétarien, ingrédients exclus |
| 2. Fixer l'objectif du repas | **Code** | bornes du médecin (onglet *Profil* → *Objectifs nutritionnels*), sinon repères 45–60 g de glucides par repas, 15–20 g par collation, sodium 650 mg ; si les glycémies des 7 derniers jours sont souvent hautes, le repas vise le bas de la fourchette |
| 3. Composer 5 repas variés | **Gemini (IA)** | reçoit seulement des codes d'aliments Ciqual, le type de repas, les goûts et l'envie du patient, **aucune donnée personnelle ni glycémie brute** ; il choisit des combinaisons appétissantes et leur donne un titre |
| 4. Calculer et vérifier | **Code** | calcule les portions en grammes à partir des vraies valeurs Ciqual, recalcule glucides/sodium, **rejette** tout repas hors objectif ou contenant un code inventé ; complète par des repas « règles » si besoin |

Sans clé Gemini (ou si l'IA échoue), les 5 repas sont composés uniquement par les règles : l'application fonctionne toujours. Chaque carte indique **« Composé par l'IA, vérifié »** ou **« Règles »**. Quand le patient clique « J'ai mangé ce repas », la composition et les glucides sont enregistrés et apparaissent dans le tableau de bord mensuel du médecin (glucides moyens par repas).

L'IA ne prescrit rien : pas de dose, pas de modification de traitement. Les propositions sont des exemples de repas conformes aux objectifs fixés par le médecin.


## 11. Mise à jour du 4 décembre 2026

### Médecin
- **« Comment le lui dire ? »** (onglet *Aide à l'entretien*) : le médecin écrit librement ce qu'il veut dire ; Gemini propose la phrase à dire (et sa version en dialecte tunisien ou en anglais selon la langue du patient), une image concrète, les objections probables avec une réponse, la question de vérification et des formulations à privilégier.
  - Anonymisation par l'application **avant** l'envoi : nom et prénom du patient, e-mails, téléphones, dates précises → `[patient]`, `[e-mail]`, `[téléphone]`, `[date]`.
  - Garde-fous vérifiés par le code : toute partie de la réponse qui ajoute un **chiffre**, un **médicament**, une **dose** ou un terme de traitement absent du texte du médecin est retirée et signalée (ex. « metformine » n'est accepté que si le médecin l'a écrit).
  - Le texte n'est **jamais enregistré** ; le journal d'audit garde seulement « assistant utilisé » et la date. Rien n'est envoyé au patient.
- **Fiche patient et Nouveau patient** : langue (Français / Anglais / Dialecte tunisien), ancienneté de la maladie (ou « moins d'un an »), état socio-économique, acceptation du diabète, poids et taille, fonction rénale (stade + DFG), comorbidités (dont gastroparésie) avec « Autre » + précision, croyances avec « Autre » + précision.
- **Traitement (diabétique)** : choix « Médicament (comprimé) » → *Metformine 850 mg* proposé ; « Injection d'insuline » → nom de l'insuline à saisir.
- **Alimentation** : consignes (sel réduit, fibres, réduction calorique, protéines avec limite en g, autre consigne), régimes (végétarien, végétalien, pescétarien, autre), allergies (gluten, lactose, fruits à coque, œufs, poissons/fruits de mer, autre).
- **Prises non prises / non validées** : carte en haut de l'*Évaluation mensuelle* (30 jours) et badge dans *Mes patients* (7 jours).

### Repas (catalogue et Ciqual)
| Consigne | Effet |
|---|---|
| Sel réduit | retire les repas « sel élevé » |
| Enrichi en fibres | repas riches en fibres (≥ 14 g / 1 000 kcal) en premier |
| Réduction calorique | repas les moins caloriques en premier |
| Protéines contrôlées | garde les repas sous la limite ; sans chiffre : aucun filtre et « Consigne à préciser par votre médecin » |
| Autre consigne, régime « autre », allergie « autre » | affichées au patient, sans filtrage |
| Régimes et allergies cochés | filtres durs (catégorie Ciqual + mots-clés des ingrédients) |
| Départage à préférence égale | le plus riche en fibres ; **gastroparésie** : le repas mangé le moins récemment |

### Rappels de traitement
- À l'heure prévue : **alerte à l'écran de 20 secondes** (son, lecture vocale, gros boutons « Je l'ai pris » / « Pas pris »), répétée toutes les 5 minutes, **3 fois au maximum** tant que la prise n'est pas validée.
- Chaque alerte est comptée par le serveur ; une prise sans réponse 30 minutes après l'heure est « non validée » et visible par le médecin.
- Limite : sans serveur de notifications, l'alerte ne s'affiche que si l'application est ouverte (onglet ou application installée).

### Patient : langue, voix, pictogrammes, vidéos
- Interface patient en **français, anglais ou dialecte tunisien** (lettres arabes, de droite à gauche). Langue choisie par le médecin, modifiable par le patient (en-tête, profil, écran de connexion). L'interface médecin reste en français.
- **Lecture vocale** (bouton « Écouter » / « اسمع ») sur les écrans, leçons, situations et alertes. Voix du navigateur en français et en anglais. En dialecte tunisien, aucune voix de synthèse n'existe : déposez des enregistrements MP3 dans `frontend/public/audio/darija/` (liste des phrases et procédure dans le `README.md` de ce dossier) ; sans enregistrement, une voix arabe du navigateur est utilisée si l'appareil en a une.
- **Saisie vocale des chiffres** (glycémie, poids) : bouton « Dire le chiffre » (Google Chrome, micro autorisé). Reconnaît « un virgule vingt-six », « 126 », « one point two », « ١٢٦ »…
- **Pictogrammes** : moment de la mesure, type de repas, activité, prises ; grands boutons.
- **Vidéos en dialecte tunisien** dans les modules : M1 (pieds), M2 (insuline), M3 (hypoglycémie), Ramadan — fichiers dans `frontend/public/videos/`. Pour en ajouter : déposer le `.mp4` et l'image dans ce dossier puis ajouter une entrée `videos` au module dans `backend/src/content/education.js` (et son titre traduit dans `education.i18n.js`).
- Les textes en dialecte tunisien (`frontend/src/i18n/dictionary.js`, `backend/src/content/education.i18n.js`) sont **à faire relire par un membre tunisien de l'équipe**.


## 12. Mise à jour du 4 décembre 2026 (soir)

### Base de 50 repas tunisiens (Anses-Ciqual 2025)
- Données : `backend/src/content/tunisianMeals.json` (50 repas, 423 ingrédients, mesures ménagères), converties depuis `base_50_repas_ciqual2025.xlsx` ; `cookedToRaw.json` (83 ingrédients cuit → cru, pour une future liste de courses).
- **Le médecin choisit une méthode (exclusive)** dans *Fiche patient* : **méthode de l’assiette** ou **fourchette de glucides** (petit-déjeuner et déjeuner/dîner ; vide = 25–35 g et 40–60 g).
- **Sélection de 5 repas** (`GET /api/meals/base-plan`) : moment (petit-déjeuner, déjeuner, dîner, + shour/ftour si jeûne autorisé), goûts et envie du patient, sel réduit (repas « sel élevé » ou > 1 g exclus ; automatique si hypertension ou maladie rénale), régimes, allergies, ingrédients exclus, limite de protéines, fibres / calories, départage fibres (ou variété si gastroparésie). En fourchette de glucides, le féculent principal est ajusté (×0,5 à ×2) ou le repas est écarté. Gemini (facultatif) choisit 5 repas **parmi les candidats déjà validés** ; il ne reçoit que des identifiants et des noms de plats.
- **Affichage patient** : méthode de l’assiette → conseil assiette, assiette dessinée, mesures ménagères, sans grammes de glucides. Fourchette → deux lectures : « Je compte mes glucides » (total, fourchette, grammes et glucides par aliment) et « Je mesure à l’œil » (mesures ménagères).

### Protocole d’hypoglycémie
- Protocole standard ADA prérempli, **modifiable par le médecin** (une ligne par étape ; acarbose : écrire « glucose »).
- « Rompez votre jeûne immédiatement » ajouté automatiquement si le médecin coche **jeûne autorisé**.
- Texte fixe pour l’aidant toujours affiché. Ensuite : « Ça va mieux ? » ; **Non → signalement au médecin** (carte *Signalements* et badge dans *Mes patients*).
- Prédiabète : pas de protocole d’hypoglycémie.

### Rotation des sites d’injection
- Carte du corps (face / dos, 8 zones). Toucher une zone verte enregistre l’injection ; la zone devient **rouge** et reste au repos **X jours** (réglable par le médecin, 3 par défaut) ou jusqu’à ce que toutes les autres zones aient servi. Une zone rouge ne peut pas être choisie (infobulle avec la date). Le patient n’est jamais bloqué : si tout est rouge, la plus ancienne se libère.
- Données enregistrées en base (prises du traitement) ; le bouton « Réinitialiser le cycle » (tests) est local au navigateur.

### Suspension de l’accès
- *Fiche patient* → « Suspendre l’accès » : le patient ne peut plus se connecter et voit un message l’invitant à revenir en consultation. Ses données sont conservées.

### Activité physique (DT2 et prédiabète)
- 10 activités et MET issus de `donnees_activite_physique.xlsx` (Compendium 2024) ; durées 10/20/30/45/60 min ; moment par rapport aux repas.
- Minutes comptées : légère ×0, modérée ×1, forte ×2 ; renforcement compté en séances. Activités fortes visibles seulement si le médecin les autorise. Objectif réglable (150 min par défaut).
- Repères : minutes ≥ objectif, ≥ 3 jours actifs, ≤ 2 jours de suite sans activité, 2 à 3 séances de renforcement non consécutives.
- DT2 sous insuline ou sulfamide : question « Malaise pendant ou après ? » → signalement au médecin.
- Patient : messages d’encouragement concrets. Médecin : tableau factuel par semaine (« 130 min (repère 150) ↑ +40 min »), sans alerte ni interprétation ; prédiabète : pesée hebdomadaire et évolution vers l’objectif −7 %.
- Le calcul reproduit exactement l’exemple « Fatma » du fichier (test automatique).

### Vidéos ajoutées
- Prédiabète : « Comment le prédiabète agit comme un feu jaune » ; M2 : « Maîtriser ses injections d’insuline sans stress ».

## Démonstration prête à l'emploi
`cd backend && npm run seed-demo` crée 1 admin, 2 médecins et 10 patients fictifs avec 45 jours d'historique. Comptes et scénario : **COMPTES-DEMO.md**.

## Mise à jour du 4 décembre (soir) — Dima Labes
- Nouveau nom **Dima Labes / ديما لاباس**, écran de chargement (logo qui tourne, slogan qui apparaît et disparaît ; immobile si « réduire les animations » est activé).
- Quiz IA par module, adaptés au profil ; rien sur l'insuline ni les injections pour un patient sous comprimés ou prédiabétique (filtre par le code).
- Fourchette de glucides : glucides de chaque ingrédient affichés.
- Prédiabète : pas d'onglet ni d'ajout de traitement (bloqué aussi côté API) ; analyses HbA1c et glycémie à jeun seulement (HGPO 2 h retirée).
- Médecin : spécialité Médecin généraliste ou Endocrinologue.
- Éducation : titres sans « Module N » (vidéos, sous-titres et contenu inchangés).
