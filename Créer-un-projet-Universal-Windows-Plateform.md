### Marche à suivre sur comment créer un projet UWP.

[Créer un projet Universal Windows Plateform.pdf](https://github.com/guillaumemouchet/MakeYourRing/files/12439185/Creer.un.projet.Universal.Windows.Plateform.pdf)

<span dir="">Cette marche à suivre est partiellement inspirée du tuto de </span>[<span dir="">Suraj Pattar</span>](https://www.youtube.com/watch?v=dOsYerpKloY)<span dir="">.</span>

1. <span dir="">Créer un projet Unity 3D avec 2020.3.45f LTS, en y ajoutant les dépendances UWP et ILL2CP</span>
2. <span dir="">Mettre en place Visual Studio avec les informations suivantes</span>
   1. <span dir="">VS community 2022</span>
   2. <span dir="">Développement pour la plateforme Windows Universelle</span>
   3. <span dir="">Développement .NET et C++</span>
   4. <span dir="">Développement de jeux avec Unity et C++</span>
3. <span dir="">Dans les détails de l'installation il faut avoir en plus pour UWP</span>
   1. <span dir="">Connectivité des périphériques USB</span>
   2. <span dir="">C++ (V.143) outils de la plateforme Windows</span>
   3. <span dir="">Kit de développement logiciel (SDK) Windows 10</span>

      ![image.png](/isc/2022-23/niveau-3/3285-tb-il/276/MakeYourRing/-/wikis/uploads/fa4a073ddbc4fe6f4a605bb85886bd2f/image.png)  

      ![image.png](/isc/2022-23/niveau-3/3285-tb-il/276/MakeYourRing/-/wikis/uploads/012e8173b0a9cd0864a3a7a270a542fe/image.png)  

![image.png](/isc/2022-23/niveau-3/3285-tb-il/276/MakeYourRing/-/wikis/uploads/ba75b56b12d8dcfde777466f8d752226/image.png)  

4. <span dir="">Mettre en place le MRTK dans le projet Unity grâce au premier Tuto</span>
5. <span dir="">Avoir les informations du Build settings comme suit</span>

![image](/isc/2022-23/niveau-3/3285-tb-il/276/MakeYourRing/-/wikis/uploads/faa69f72dd2c3f8e872264e8d02fa5e6/image.png)  

 6. <span dir="">Il est ensuite possible de faire un build dans un folder vide "Builds"</span>
 7. <span dir="">Le build peut prendre un peu de temps (5 minutes), une fois fini, il faut lancer la solution avec VS 2022.</span>
 8. <span dir="">En sélectionnant la solution il faut mettre les informations en haut comme suit**.**</span>![image](uploads/84226ac07ae144aa08e851c3cbee32da/image.png)
 9. <span dir="">Le HoloLens doit être connecté en filaire ainsi qu'être allumé (il est recommandé d'avoir débloqué le mode développeur)</span>
10. <span dir="">Depuis "Débuggage" il faut lancer une "exécution sans débogage", ce qui peut prendre relativement beaucoup de temps, il faut faire attention à ce que le HoloLens ne se mette pas en veille.</span>
    1. <span dir="">Lors de la première connexion il faudra rentrer un code pin pour faire une liaison entre les deux, il se trouve dans le "mode développeur".</span>
11. <span dir="">Sinon le projet continue sa compilation et son installation. Il supprime l'ancien projet et en met un nouveau à la place.</span>
12. <span dir="">Il suffit d'enfiler le HoloLens et une fois que l'application s'est lancée il sera possible de le débrancher la visualisation du monde se fait par défaut, il faut faire attention à notre position quand on lance l'application pour ne pas se retrouver avec des objets cachés derrière un mur.</span>
