<!-- ce tuto s'adresse à un public débutant, qui n'est pas familier avec un environnement de développement linux -->

## Environnement de développement

###  Environnement de développement virtuel

Pour éviter au projet d'interférer avec le système, et pour choisir facilement les versions des langages utilisées, on peut créer un environnement de développement virtuel avec virtualenv.

    virtualenv -p python3 .env
    source .env/bin/activate