### Marche à suivre sur comment créer un projet PC Remoting.
[Créer un projet PC Remoting.pdf](https://github.com/guillaumemouchet/MakeYourRing/files/12439189/Creer.un.projet.PC.Remoting.pdf)

Le tuto de [Suraj Pattar](https://www.youtube.com/watch?v=dOsYerpKloY) aide à la mise en place de certains points.

1. Créer un projet Unity 3D avec [2020.3.45](https://unity.com/releases/editor/whats-new/2020.3.45) LTS depuis [Unity Hub](https://unity.com/unity-hub)
2. Installer le [MixedRealityFeatureTool](https://learn.microsoft.com/en-us/windows/mixed-reality/develop/unity/welcome-to-mr-feature-tool) et le lancer
   1. Sélectionner le chemin de son projet
   2. Installer les features selon les images ![Mixed Reality Toolkit](uploads/32a06a2ac8c7e3a226b9a3e29b61c6b7/image.png) ![Platform support](uploads/f421e295fcfd565a75d370b5277899d6/image.png)
   3. "Get features" ensuite les "Validate" avant des les "Import"
3. Ouvrir le projet pour la première fois peut prendre du temps
4. Une page Mixed Reality s'ouvre dans Unity Editor, sinon aller l'ouvrir depuis l'onglet
   1. Choisir "Unity OpenXR plugin"
   2. Installer les TMP essentiels
   3. "Apply" et accepter les autres fonctionnalités
5. Il faut ensuite changer de plateforme de build comme l'image suivante ![image](uploads/fa5e888d5c1d2ea481ed9e185ae00dd1/image.png)
   1. Aller dans les players Settings (faire attention de bien changer le sous-onglet) ![sous-onglet](uploads/7e829bb91cb3abfb863980c8bd72e724/image.png)
   2. Dans l'onglet "Player" avoir les paramètres suivants, ils permettent d'éviter des erreurs de compilation de la librairie "StandaloneFileBrowser" ![Player](uploads/05be94127edf10da8d9754a226b1430d/image.png)
   3. Dans l'onglet "Graphics" il faut ajouter un nouveau Shader, cela permet de faire fonctionner OBJImporter de Dummiesman ![Graphics](uploads/1e867742d581c0748be95c124ae9092d/image.png)
   4. Dans l'onglet "XR plugin-Management" avoir les paramètres suivants ![image](uploads/bda1aba26a37fd50dce0cdd9af099f02/image.png)
   5. Dans l'onglet "Open XR" changer les paramètres comme suit, ne pas oublier les "Interactions Profiles".![image](uploads/043e9a4ec4bb7f9a3e3b50b071e4f9ec/image.png)
   6. Finalement "Project Validation" ne doit pas donner d'erreur, des warnings peuvent être présents