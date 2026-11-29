# Storyboard — nouvelle icône animée Platypus Coffee

Références : `ref_image0_actuelle.png` (image 0 actuelle, à garder), `ref_animation_actuelle.png` (animation actuelle).

**Objectif** : la 1re image = l'icône statique. Un seul geste lisible (servir un café → gain). Boucle propre.
**Format** : carré 1:1, 314×314 (comme l'actuelle), MP4 H.264, 30 fps, **4 s = 120 images**, poids visé < 500 Ko.
À vérifier dans la doc Poki for Developers avant l'export : formats et poids acceptés.

## Plan par plan

| # | Temps | Images | Plan | Action | Caméra |
|---|---|---|---|---|---|
| 1 | 0,0–1,3 s | 0–39 | **Portrait héros** (= icône statique) : ornithorynque de face, lunettes, nœud rouge, fond vert à rayons | Respiration légère, vapeur qui monte, clignement à 0,6 s, la tasse se soulève de ~10 px | Fixe, zoom très lent 100→104 % |
| 2 | 1,3–1,6 s | 39–48 | **Transition** : poussée dans la tasse (zoom 100→250 %), fondu vers la scène de jeu | La tasse remplit l'écran puis se révèle dans le comptoir | Zoom avant rapide, 9 images |
| 3 | 1,6–2,6 s | 48–78 | **Gameplay serré** : comptoir, ornithorynque ≥ 45 % de la largeur, client lapin en face | L'ornithorynque pose la tasse, le client la prend | **Fixe**, aucun déplacement |
| 4 | 2,6–3,3 s | 78–99 | **Gain** : bulle café bleue puis pièces dorées qui sautent du client vers le haut | Pièces + compteur « +$ » qui grossit (effet « pop », ×1,3 puis retour) | Fixe, petit shake de 2 px à l'impact |
| 5 | 3,3–4,0 s | 99–120 | **Retour au portrait** | Fondu enchaîné de 0,3 s vers l'image 0 exacte (boucle) | Dézoom 104→100 % |

## Règles de lisibilité
- Le héros occupe au moins la moitié de la largeur dans les plans 1 et 3.
- Pas de déplacement de caméra dans le gameplay : le mouvement vient des personnages et des pièces.
- **Fond vif** : sol plus saturé ou plus clair que l'actuel marron ; contour clair autour du héros (le contraste est faible aujourd'hui).
- Un seul texte maximum (« +$ »), gros, avec contour.
- Jamais plus de 1 coupe franche. Les concurrents sont à 10 coupes ou plus : on se démarque par la clarté.
- Plan 1 identique à l'icône statique **pixel pour pixel** à l'image 0.

## Capture depuis le jeu
- Caméra de capture dédiée, orthographique, **cadrage serré** sur le comptoir (pas la vue de jeu).
- Enregistre à 60 fps en 628×628 ou plus, puis réduis à 314×314 (meilleure netteté).
- Prévois un décor de capture : sol saturé, pas de HUD, pas de tutoriel.
- Si le jeu est en Unity, un script de capture avec la caméra dédiée suffit ; je peux t'écrire la classe C# si tu me dis comment la scène est organisée.

## Plan de test A/B (une seule variable à la fois)
1. **V1** : même animation, mais plan 1 = nouvelle icône statique. Mesure : clics sur la vignette.
2. **V2** : nouvelle animation 4 s complète. Mesure : clics et départ avant 5 s.
3. Garde chaque version au moins plusieurs jours pour lisser les variations.
