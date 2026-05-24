# Objectif : Génération du Support Final Commenté (Annale 2025)

## User Review Required
Aucun risque majeur, mais je vais éditer les 8 fichiers Java pour y ajouter des commentaires pédagogiques très détaillés sans **jamais modifier la moindre ligne de code ou de logique**. Ensuite, je générerai les fichiers HTML et PDF finaux. Est-ce que cela te convient de modifier les fichiers `.java` directement, ou préfères-tu que les commentaires soient uniquement dans le document final HTML/PDF ? (Je prévois de commenter directement les fichiers `.java` puis d'extraire le code).

## Open Questions
- Le design du fichier HTML doit-il inclure un CSS spécifique (ex: mode sombre, ou style académique) ? Je vais utiliser un style clair et académique par défaut, adapté à l'impression.
- La machine dispose-t-elle de `pandoc` et `wkhtmltopdf` (ou similaire) pour générer le PDF ? Je vais tester la commande lors de l'exécution.

## Proposed Changes

### Fichiers Java (Ajout de commentaires uniquement)
Je vais ajouter des commentaires Javadoc (`/** ... */`) et des commentaires en ligne (`//`) pour expliquer chaque concept clé mentionné dans tes consignes. Aucun code exécutable ne sera modifié.
#### [MODIFY] App.java
#### [MODIFY] Base.java
#### [MODIFY] TarifsOfficiels.java
#### [MODIFY] IDrone.java
#### [MODIFY] Drone.java
#### [MODIFY] DroneTransport.java
#### [MODIFY] Flotte.java
#### [MODIFY] DroneInefficientException.java

### Fichiers de Documentation
Je vais créer un fichier Markdown intermédiaire, puis le convertir.
#### [NEW] SUPPORT_ANNALE_2025_FINAL_COMMENTE.md (Intermédiaire)
#### [NEW] SUPPORT_ANNALE_2025_FINAL_COMMENTE.html (Cible)
#### [NEW] SUPPORT_ANNALE_2025_FINAL_COMMENTE.pdf (Cible)

## Verification Plan
1. Compiler le projet complet (`javac`) après l'ajout des commentaires pour vérifier que le code est resté intact et fonctionnel.
2. Ouvrir le fichier HTML généré pour s'assurer que la mise en page (sommaire, index, code) est parfaite.
3. Vérifier la bonne génération du PDF via `pandoc`.
