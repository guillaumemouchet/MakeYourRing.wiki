# MakeYourRing

## Useful links

* [Comment compiler](https://www.youtube.com/watch?v=jNyF4Whh_Uw)
* [Tuto Holo 2](https://learn.microsoft.com/en-us/windows/mixed-reality/develop/unity/tutorials)
* [build and deploy](https://learn.microsoft.com/en-us/windows/mixed-reality/develop/unity/build-and-deploy-to-hololens)
* [Tuto unity Holo 2](https://www.youtube.com/watch?v=dOsYerpKloY)
* [Modele 3D](https://learn.microsoft.com/fr-fr/windows/mixed-reality/design/3d-modeling)
* [Blender pour Hololens 2](https://learn.microsoft.com/fr-fr/dynamics365/mixed-reality/guides/3d-content-guidelines/blender)
* [Begginer Hololens 2](https://learn.microsoft.com/en-us/training/paths/beginner-hololens-2-tutorials/)
* [Sauvegarde d'empalcement entre les executions](https://codeholo.com/2020/09/24/anchoring-objects-with-local-anchors-and-persisting-with-hololens-2/)
* [Object follower](https://gamedev.stackexchange.com/questions/120410/make-object-follow-another-object-while-keeping-the-same-distance-from-it)
* [Lecture de fichier Unity](https://learn.microsoft.com/en-us/answers/questions/1168181/hololens-2-create-open-read-write-files-via-coding)
* [OpenFilePicker](https://stackoverflow.com/questions/66281959/system-exception-getting-called-when-assessing-openfilepicker-on-hololens/66282480#66282480)
* [Read File with UWP](https://learn.microsoft.com/en-us/windows/uwp/files/quickstart-reading-and-writing-files)

## Différents lien utile pour l'état de l'art

Tous ces liens seront expliqué dans le rapport

* [beldiamond](https://www.beldiamond.com/fr/blogs/news/how-technology-is-changing-the-jewellery-industry)
* [lofficielhb](https://www.lofficielhb.com/bijouterie-joaillerie/realite-augmentee-entreprise-atomic-digital-design-expertise-luxe/)
* [d1wqtxts1xzle7](https://d1wqtxts1xzle7.cloudfront.net/64118259/virtual-jewellery-shopping-using-augmented-reality-IJERTV9IS070026-libre.pdf?1596790098=&response-content-disposition=inline%3B+filename%3DIJERT_Virtual_Jewellery_Shopping_using_A.pdf&Expires=1680531060&Signature=LTUHTgQSwDo9yMsNRwsd\~FXf95f2bGHs8bjxAKJDR4y1JD79Y8W2buX6RTDVAV56j0TJq3Nhp7kE5ERvE-teEQJtUh02iIF8p8Q9PjmZXXaxxNhVPhhsD1B2jqOLNKruTUWaUzdkMiX0Yd3Uw3Dk27Tt7AEWG2VXdb3v8pMxOS\~iyj4qz5EcerK-WGqBCpKYJadzlGFytwWD51EyPRSlhai6HjeAlyYd5gzkuMEM4dgmebKHMgPmpGTHijCHc2DNDqQYQtJCSp2TiSS51mo\~7e\~Di935oOgfrWuKfdYbJ8uc2ouHgrQDzXSY9quiX08qaLNUurkciCfCwHVEj6Gycg_\_&Key-Pair-Id=APKAJLOHF5GGSLRBV4ZA)
* [researchgate](https://www.researchgate.net/profile/Courvoisier-Francois-H/publication/347849681_Le_phygital_une_nouvelle_approche_centree_client_pour_l'horlogerie/links/5fe4f9e045851553a0ead1f4/Le-phygital-une-nouvelle-approche-centree-client-pour-lhorlogerie.pdf) Voir google scholar, et dans l'horlogerie de manière globale

## Utiliser le remote pour éviter de build

* Installer sur le hololens :
![holo](https://github.com/guillaumemouchet/MakeYourRing/assets/81307351/576c37ea-d671-4d14-a624-ccf4b837fb40)

* Lancer sur unity : 
![holo1](https://github.com/guillaumemouchet/MakeYourRing/assets/81307351/58d0c196-6fb2-4140-a44c-97fb4a7ce958)

### Tests divers

L'importation de l'objet se fait via Unity de manière très simple. Il suffit d'y apporter le .obj ainsi que les différents assets nécessaires. Ou alors d'importer depuis l'asset store de Unity.

Le déplacement des objet se fait facilement avec 2 scripts d'objets, "Object Manipulator" et "NearInteractoinGrabbable". La rotation d'un objet se fait en l'attrapant ave les deux mains et en tournant la main sur le poignet. Le changement de taille se fait en attrapant l'objet à 2 main et en tirant vers l'extérieur pour l'aggrandir et en tirant vers l'intérieur pour le réduire. Les tests dans le simulateur Unity, il est facile de déplacer des objets et de les voir.

Il suffit de trouver un moyen de porter un objet ainsi que les coller ensemble.

La fusion des objets n'est pas si trivial que prévu, pour l'instant quand deux objets rentrent en contact un devient le leader et l'autre le suivra sans être pour l'insant très précis et coller. Il est mainteantn possible de supprimer des objets de la scène, delete supprime le dernier selectionné. Pour décoller des objets (ce qui n'est pas encore possible) il faudrait pouvoir couper la liason leader mais il est plus simple de destroy l'objet et de le remettre pour l'instant.

Une nouvelle manière de faire pour fusionner les objets à été trouvé, il faut changer le transform d'un des objets avec setParent(other.transform). pour les défusionner ce qui se fait est que quand il sont trop loin les un des autres ils se séparent, avec setParent(null); Il y a toujours le système de leader pour savoir qu'elle pièce doit être déplacée pour déplacer toutes les autres et si on la supprime on supprime tout ce qui va avec.
Pour faire une action quand on prend un object.
![man](https://github.com/guillaumemouchet/MakeYourRing/assets/81307351/c469c0df-f808-48f9-aa82-8d9e69b77abc)
