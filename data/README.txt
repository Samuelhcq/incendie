ALBERES — JEU DE TEST SYNTHETIQUE (aucune donnée IGN réelle)

CRS EPSG:2154 (Lambert-93). Emprise: x=[695000,705000], y=[6149500,6159500] m. Domaine de 10 km x 10 km. Le relief et les classes sont artificiels, sans correspondance garantie avec le terrain réel.
CSV: i,j,x,y,z,landcover,F0,T0,vx,vy. Indices à partir de zéro, i varie le plus vite; x vers est, y vers nord de la grille. Coordonnées au centre des cellules, altitude en m, T en K, vent en m/s.
Classes: 0 eau, 1 bâti, 2 roche, 3 prairie, 4 agriculture, 5 maquis, 6 feuillus, 7 conifères. F0 respectivement 0,0,0,0.4,0.5,0.8,0.9,1. Les classes 0 ne sont pas présentes dans ce jeu.
Maillage maître 512²; interpolation bilinéaire du relief, plus proche voisin pour les classes. Résolutions 256,512,1024,2048; pas 10000/N m.
Foyer: (699500,6153500) m, rayon 100 m, 900 K sur cellules combustibles du disque, 293 K ailleurs. Vent initial nul (scénario S1); modifier selon le scénario.
Carte alberes.png: représentation des données synthétiques, non carte IGN.
Pour remplacer les données par des données réelles: utiliser un MNT et une occupation du sol couvrant toute l'emprise (y compris Espagne si nécessaire), reprojeter en EPSG:2154 et rééchantillonner sur la grille.
