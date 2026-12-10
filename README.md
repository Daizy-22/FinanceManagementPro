# 💼 FinanceManager Pro – Gestion financière pour PME

FinanceManager Pro est une application web SaaS qui centralise la gestion financière d'une PME : comptabilité, facturation, trésorerie et reporting.

Ce dépôt contient la **suite de tests de l'API** et la **charte graphique** de l'application. Le code source complet (backend et frontend) est sur le dépôt [Evilfrst/Financemanager](https://github.com/Evilfrst/Financemanager).

## ✨ Fonctionnalités testées

La suite [`backend_test.py`](backend_test.py) vérifie les points d'accès principaux de l'API :

| Module | Ce qui est testé |
|---|---|
| Authentification | Connexion, utilisateur courant, **double authentification (2FA)** |
| Entreprise | Création et lecture des informations de la société |
| Comptabilité | Plan comptable, écritures de journal |
| Facturation | Factures et devis |
| Banque et trésorerie | Comptes bancaires, transactions, prévisions de trésorerie |
| Reporting | Rapports financiers |
| Administration | Gestion des utilisateurs, données de démonstration |

Le script affiche le résultat de chaque test et un bilan final (tests réussis / échoués).

## 🛠️ Stack de l'application

- **Backend** : Python, FastAPI, MongoDB, authentification JWT et 2FA (TOTP)
- **Frontend** : React, Tailwind CSS, composants shadcn/ui
- **Design** : charte « Swiss Precision meets Fintech », décrite dans [`design_guidelines.json`](design_guidelines.json)

## 🚀 Lancer les tests

Les identifiants ne sont pas écrits dans le code : le script les lit dans des variables d'environnement.

```bash
pip install requests
export FM_API_URL="http://localhost:8001/api"   # URL de l'API (valeur par défaut)
export FM_TEST_EMAIL="ton-compte-de-test@exemple.fr"
export FM_TEST_PASSWORD="ton-mot-de-passe-de-test"
python backend_test.py
```

Sous Windows (PowerShell), remplace `export NOM="valeur"` par `$env:NOM="valeur"`.

## 👩‍💻 Auteure

**Daizy Momha** · [GitHub](https://github.com/Daizy-22) · [LinkedIn](https://www.linkedin.com/in/daizy-momha)
