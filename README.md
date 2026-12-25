# French tacos en 3D

Un french tacos entièrement généré en code avec [Three.js](https://threejs.org) : aucun modèle ni image externe.

Quand la caméra est immobile, la page moyenne 320 images où la lumière, le ciel et l'objectif bougent un peu : ombres douces, occlusion et flou d'arrière-plan s'affinent en quelques secondes. Les matières (galette, frites, viande, fromage) sont calculées au pixel dans les shaders.

Ouvrez `index.html` dans un navigateur (connexion requise : Three.js et les polices viennent d'un CDN).

- **Vue** : entier, coupé, déballé
- **Viande** : poulet, hachée, merguez
- **Sauce** : blanche, algérienne, samouraï
- Glisser pour tourner, molette ou pincement pour zoomer

Les dimensions (`L`, `W`, `H`), les matières (`MATIERES`), `VIANDES`, `SAUCES` et `VUES` se modifient directement dans `index.html`.
