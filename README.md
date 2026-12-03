# TP5 - Déploiement sécurisé (binôme 09)

Application Flask, Gunicorn et reverse proxy Nginx. Ports du laboratoire : HTTP 15901 et HTTPS 15902.

Copier `.env.example` vers `.env` et fournir des valeurs de test locales. Ne pas versionner `.env` ou les certificats privés.

Le certificat est auto-signé et limité au laboratoire. `curl -k` sert uniquement au diagnostic ; la validation du certificat doit rester active dans un déploiement réel.

Le workflow `securite` vérifie les secrets, le code, les dépendances et l'image. Les scénarios de défaut sont isolés sur leurs branches et ne doivent pas être fusionnés.

`Dockerfile.risque` est un support local de comparaison, exclu du dépôt. Les clés qu'il contient sont des valeurs factices du sujet.

Validation CI : scenario 3, controle de commande systeme.
