# Erreurs rencontrées

## TP1, étape 5 : échec du test de version de Python

Le test `test_version_de_python_suffisante` échouait, car l'environnement virtuel `.venv` avait été créé avec Python 3.11.9 alors que le projet exige Python 3.12 ou plus récent. Après la reconstruction de `.venv` avec Python 3.12.10, les 4 tests passent, sans modification du test.

## Panier : mauvaise indentation de `class Panier`

Dans `soukconnect/panier.py`, la ligne `class Panier:` était indentée à l'intérieur de la classe `LignePanier`. Le module `panier.py`, et tout ce qui l'importe, ne pouvait donc même pas être importé. `Panier` est maintenant une classe de premier niveau.
