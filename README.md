# kraken-sample-python-broken-manifest

Variante cassée de `kraken-sample-python` : le manifeste `kraken.yml` n'est pas valide. Type détecté : `python`.

Attendu dans la CI : la validation du manifeste échoue, pas d'image publiée, pas de déploiement.

Le contrôle requis `kraken / lint-test` lit le champ `schedule`. La valeur « tous les jours à 6h » provoque une erreur de validation avant le build.

## Limites

Ce dépôt n'a pas de `Dockerfile` : il ne passe pas tel quel le workflow du Lab 3b. Il sert à la détection des types, aux tests du projet et à la soutenance.
