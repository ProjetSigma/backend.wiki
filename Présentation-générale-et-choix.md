# Présentation générale, choix d'architecture

## Introduction
Sigma est une plateforme communautaire à destination des écoles d'ingénieur françaises. Les principales fonctionnalités sont donc :
* un annuaire structuré ;
* un calendrier d'événements partagé et personnel ;
* un système de publications avec une gestion fine de la visibilité ;
* ...

## Modèles utilisés
Sigma utilise un certain nombre de modèles pour représenter les objets en jeu dans une telle plateforme.
Voici la liste des principales entités utilisées :

### Utilisateur
Un utilisateur, ou `User`, représente une personne physique qui utilise le service.  
Il est identifié par une adresse email avec laquelle il peut se connecter.  
Un utilisateur possède également un nom, un prénom, un mot de passe et un *username*.

#### Visibilité
Tout utilisateur authentifié sur Sigma peut voir les noms et prénoms de tous les autres utilisateurs (au moyen d'une recherche par exemple).
Ceci est nécessaire pour retrouver quelqu'un d'une autre école par exemple. On appellera *informations minimales* d'un utilisateur, ses nom, prénom et *username*.

Pour voir plus d'informations sur un utilisateur (email, photo, groupes, etc.), je dois remplir l'une des conditions suivantes, vérifiées dans cet ordre (Règles Normales de Visibilité des Utilisateurs) :  

1. Je partage un cluster avec cet utilisateur.
2. Je partage un groupe avec cet utilisateur.

### Groupe
Comme tout réseau social, Sigma permet aux utilisateurs de se rassembler par *groupe*. 
Un groupe (`Group`) est une notion très générique dans Sigma, et peut représenter aussi bien une école qu'un groupe de discussion entre utilisateurs.  

### Visibilité
Un groupe peut être *public* ou *privé*, ce qui constitue le premier branchement dans les Règles Normales de Visibilité des Groupes :

1. Si un groupe est *public*, tout le monde peut voir qu'il existe et a accès à son nom et au nombre de membres.
2. Si un groupe est *privé*, je peux voir les informations de base (nom et nombre de membres) si je remplis l'une des conditions suivantes :
  1. je suis *membre* du groupe ;
  2. le groupe a été *reconnu* (*acknowledged*) par un cluster dont je suis membre ;
  3. j'ai été *invité* dans le groupe.

### *Membership*
L'appartenance à un groupe, ou *membership* en anglais, est modélisée dans Sigma par un objet (`GroupMember` dans le backend Django, `Membership` dans le frontend Angular). Un `GroupMember` pointe donc vers un `User` et un `Group.
Des détails tels que le niveau de permission de l'utilisateur dans le groupe sont stockés dans cet objet.

#### Visibilité
Je peux voir un `GroupMember` si je peux voir l'`User` **et** le `Group` associés, suivant les Règles Normales de Visibilité présentées précédemment. 

### *Cluster*
Un `Cluster` est un `Group` particulier qui modélise un réseau de personnes assez large, en général une école. 

#### Visibilité 
Un cluster est un groupe *public*. Par conséquent, dès que je peux voir un utilisateur, je peux voir toutes les *memberships* le liant à un cluster.

### Relations entre groupes
Un groupe peut être vu comme un sous-groupe d'un cluster. Cette relation doit être validée par les deux parties (sous-groupe et cluster), et porte le nom de `GroupAcknowledgement`. 
C'est au travers de cette relation que l'on définit le type d'un groupe, par exemple "association" ou "cursus".  
Cette relation permet également de définir les Règles Normales de Visibilité des Groupes (cf. *supra*).