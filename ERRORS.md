# Erreurs rencontrées

## TP1, étape 5 : échec du test de version de Python

Le test `test_version_de_python_suffisante` échouait, car l'environnement virtuel `.venv` avait été créé avec Python 3.11.9 alors que le projet exige Python 3.12 ou plus récent. Après la reconstruction de `.venv` avec Python 3.12.10, les 4 tests passent, sans modification du test.
