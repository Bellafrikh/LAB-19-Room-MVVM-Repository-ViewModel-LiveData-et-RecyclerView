# LAB 19 : Room, MVVM, Repository, ViewModel, LiveData et RecyclerView
**Auteur :** Zaynab Bellafrikh (4IIR-G2)  
**Institution :** EMSI - École Marocaine des Sciences de l'Ingénieur

Ce projet est une application Android de demonstration illustrant la mise en oeuvre de l'architecture MVVM (Model-View-ViewModel) associee a la bibliothèque Room pour la gestion d'une base de donnees locale SQLite.

## Objectif

L'objectif de ce laboratoire est de creer une application simple de prise de notes permettant de mémoriser, consulter et supprimer des pensees ou des notes personnelles tout en respectant les bonnes pratiques de developpement Android moderne.

## Architecture

L'application suit le patron d'architecture MVVM :

1. Model : Represente par l'entite Room et le repository qui gere l'accès aux donnees.
2. View : Representee par la MainActivity et le NoteAdapter pour l'affichage des donnees.
3. ViewModel : Assure le lien entre la vue et le repository, en exposant les donnees via LiveData.

## Technologies utilisees

- Langage : Java
- Room Persistence Library : Pour l'abstraction de la base de donnees SQLite.
- LiveData : Pour l'observation des donnees en temps reel par l'interface utilisateur.
- ViewModel : Pour la gestion des donnees liees a l'interface utilisateur de manière persistante face aux changements de configuration.
- RecyclerView et CardView : Pour l'affichage d'une liste dynamique et elegante des notes.

## Structure du Projet

- data/local/Note.java : Classe entite definissant la structure de la table dans la base de donnees.
- data/local/NoteDao.java : Interface definissant les operations d'accès aux donnees (Insertion, Suppression, Selection).
- data/local/NoteDatabase.java : Classe abstraite servant de point d'accès principal a la base de donnees Room.
- data/NoteRepository.java : Classe intermediaire gerant l'accès aux differentes sources de donnees.
- viewmodel/NoteViewModel.java : Fournit les donnees a l'interface utilisateur et survit aux changements d'etat.
- ui/NoteAdapter.java : Gere la liaison entre les donnees de la liste et les elements visuels du RecyclerView.
- ui/MainActivity.java : Point d'entree de l'application gerant les interactions de l'utilisateur.

## Fonctionnalites

- Ajout de notes : Saisie d'un titre et d'un contenu pour enregistrer une nouvelle pensee.
- Affichage en temps reel : La liste se met a jour automatiquement dès qu'une modification est apportee a la base de donnees.
- Suppression individuelle : Un appui long sur une note permet de la supprimer definitivement.
- Suppression globale : Un bouton permet de vider l'integralite du journal.

## Configuration requise

- Android Studio Koala ou version superieure.
- SDK Android 36 (Compile SDK) / SDK 24 minimum.
- Gradle 8.x.



https://github.com/user-attachments/assets/0f5d496b-ccdf-41d7-9f4a-c7ce40f6b780

