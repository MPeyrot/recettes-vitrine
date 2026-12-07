# Recettes

Un carnet de recettes pour iPhone, iPhone Duo et iPad. On décrit une envie en une phrase, l'IA écrit la recette, on la relit, et elle rejoint le carnet. En cuisine, on suit une étape à la fois, minuteurs compris.

<!-- Vidéo : sur github.com, modifier ce fichier et glisser recettes.mp4 ici, à la place de cette ligne. GitHub la remplace par un lien qui s'affiche en lecteur vidéo. -->

[![Présentation de Recettes en 24 secondes](apercu.jpg)](recettes.mp4)

## Ce que fait l'app

- **Créer avec l'IA** : « Un dessert d'automne avec des pommes et du caramel » devient une recette complète. Les régimes et allergènes sont suggérés et marqués « à vérifier ». Rien n'est enregistré avant relecture.
- **Importer** une recette depuis le lien d'un site de cuisine, un texte collé ou une photo.
- **Ranger** : saison, saveur, type de plat, régimes et allergènes, recherche, filtres et favoris.
- **Cuisiner** : mode cuisine étape par étape, portions recalculées, minuteur lancé depuis l'étape.
- **iPhone, iPhone Duo et iPad** : chaque écran s'adapte à l'iPhone Duo pliable, qu'il soit fermé, ouvert à plat ou à moitié ouvert. En français et en anglais.

## Captures

<p>
  <img src="captures/accueil.png" width="180" alt="Le carnet de recettes">
  <img src="captures/ia.png" width="180" alt="Une recette créée par l'IA, à relire">
  <img src="captures/fiche.png" width="180" alt="La fiche de la tarte aux pommes, en favori">
  <img src="captures/favoris.png" width="180" alt="L'onglet Favoris">
  <img src="captures/cuisine.png" width="180" alt="Le mode cuisine avec un minuteur en cours">
</p>

## Sous le capot

SwiftUI et SwiftData, Swift 6 avec la vérification stricte de la concurrence. L'app est prête pour la synchronisation iCloud. L'IA passe par un petit serveur intermédiaire : aucune clé d'API n'est dans l'app. Pour importer depuis un lien, l'app lit d'abord les données structurées de la page (schema.org) et n'appelle l'IA qu'en secours.

## Statut

En développement, pas encore sur l'App Store. Le code source est privé : ce dépôt ne sert qu'à présenter le projet.

© 2026 Michael Peyrot. Tous droits réservés.
