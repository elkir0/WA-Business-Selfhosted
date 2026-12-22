# WA-Business-Selfhosted

Passerelle Node.js (CommonJS) + PostgreSQL pour l'API officielle WhatsApp Business Cloud de
Meta, avec une interface d'admin Preact servie sur `/admin`. Projet open source (AGPL-3.0,
pré-alpha) publié sur GitHub ; `origin` pointe vers Forgejo.

## Commandes

```bash
npm install                               # requis avant npm test (bcryptjs, pg)
npm test                                  # node --test, sans base ni réseau
node --test tests/csrf.test.js            # un seul fichier
npm run build                             # src/admin → dist/admin (sinon /admin répond 503)
node --env-file=.env src/server.js        # port 3100
npm run scan                              # gitleaks, commits seulement ; avant tout push public
```

La CI ne lance que yamllint et gitleaks : les tests se lancent à la main.

## Pièges

- Le serveur ne lit pas `.env` lui-même : `npm start` et `npm run dev` attendent des variables
  déjà exportées. `ADMIN_PASSWORD_HASH` est obligatoire quand `AUTH_MODE=password` (défaut) ;
  `npm run set-password` le génère.
- `db/schema.sql` ne contient pas les tables d'admin : une base neuve demande aussi
  `db/migrations/0010-admin-ui.sql`.
- Le renvoi des webhooks existe en double. `forwardWebhook` dans `src/server.js` est le seul
  appelé ; `src/plugins/webhook-forward/` n'alimente que l'admin, dont la liste des échecs reste
  donc vide. Un correctif dans l'un ne touche pas l'autre.
- Deux drapeaux de pause distincts : `human_takeover_until` (API `ai-pause` / `ai-resume`)
  bloque le renvoi des webhooks ; `ai_enabled` (boutons de l'admin) est stocké mais rien ne le
  consulte.
- Tout envoi par `/api/messages/send/*` dont le texte ne commence pas par `BOT_PREFIX`, modèles
  compris, passe pour une réponse humaine et suspend le renvoi une heure pour ce contact.
- `wa_id` s'écrit en chiffres seuls : un `+` crée un contact en double (`normalizeWaId` le retire).
  Le repli SMS, lui, travaille en E.164 avec `+`.
- `tests/smoke.test.js` lit `src/server.js` comme du texte (ordre des middlewares, valeurs des
  limites de débit, motifs interdits) : une simple reformulation peut le faire échouer.

## Règles

- Le code vient d'une production privée et le dépôt est public : aucun vrai numéro, identifiant
  Meta, nom de client, domaine ou adresse IP interne, y compris dans les tests, exemples et
  messages de commit. `.gitleaks.toml` exempte notamment `tests/`, `README.md`, `SECURITY.md` et
  `CHANGELOG.md` : les relire à la main.
- `/admin/api/*` n'accepte que la session d'admin, jamais `API_TOKEN`, pour qu'une fuite du jeton
  ne donne pas l'administration. Toute route qui modifie passe par `verifyCsrf` et `audit()`.
- `ENABLE_TEST_HELPERS=true` ouvre des routes qui modifient et suppriment des messages : jamais
  en production.
- Périmètre (API officielle seulement, un seul compte, pas de campagnes) et format des commits :
  `CONTRIBUTING.md`.

Variables d'environnement : `.env.example`. Repli SMS et pilotes : `docs/plugins.md`.
