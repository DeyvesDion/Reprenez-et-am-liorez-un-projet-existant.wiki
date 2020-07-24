**Les bugs**

* Correction du bug qui empêchait l'ajout d'un todo : Il y avait une erreur de syntaxe qui appelait la méthode adddItem au lieu de addItem (/js/controller.js:95)

Avant

![Avant](http://deyvesdion.fr/wiki/CaptureTop.PNG)

Après

![Après](http://deyvesdion.fr/wiki/CaptureTot.PNG)

* Correction du bug qui empêchait le 'Toggle All' au clic sur la flèche du champ de saisie : Il manquait un id à la checkbox située à gauche du champ de saisie principal, ce qui empêchait au bouton de fonctionner correctement (index.html:28)

Avant

![Avant](http://deyvesdion.fr/wiki/Captureid.PNG)

Après

![Après](http://deyvesdion.fr/wiki/Captureidc.PNG)

* Correction d'un bug où un todo créé pourrait avoir l'ID d'un todo déjà existant. (/js/store.js:83)

Avant

![Avant](http://deyvesdion.fr/wiki/Captured.PNG)

Après

![Après](http://deyvesdion.fr/wiki/Capturedc.PNG)

* Ajout d'un favicon pour ne plus avoir d'erreur 404 : Les navigateurs cherchent par défaut un fichier favicon.ico à la racine du site si aucun favicon n'est mentionné dans les meta du site. Cela implique dont une erreur 404. (index.html:10)

![favicon](http://deyvesdion.fr/wiki/Capturefc.PNG)




**Optimisation**


* Modification de la boucle 'for' dans la method 'show' de 'template()' (js/template.js)

Avant


![Avant](http://deyvesdion.fr/wiki/Captureop1.PNG)


Après

![Après](http://deyvesdion.fr/wiki/Captureop2.PNG)


* Simplification de la suppression des espaces blancs au début et à la fin du title d'un todo' (js/controller.js)

Avant


![Avant](http://deyvesdion.fr/wiki/Captureop3.PNG)


Après

![Après](http://deyvesdion.fr/wiki/Captureop4.PNG)


* Suppression du 'console.log()' dans la method 'removeItem' de 'Controller()' (js/controller.js)

Avant


![Avant](http://deyvesdion.fr/wiki/Captureop5.PNG)


Après

![Après](http://deyvesdion.fr/wiki/Captureop6.PNG)


**Les tests**

* Doit afficher des entrées au démarrage :


![Doit afficher des entrées au démarrage](http://deyvesdion.fr/wiki/Capturet1.PNG)


* Doit afficher les entrées actives :


![Doit afficher les entrées actives](http://deyvesdion.fr/wiki/Capturet2.PNG)


* Doit montrer les entrées terminées :


![Doit montrer les entrées terminées](http://deyvesdion.fr/wiki/Capturet3.PNG)


* Devrait afficher les entrées terminées :


![Devrait afficher les entrées terminées](http://deyvesdion.fr/wiki/Capturet4.PNG)


* Doit mettre en évidence le filtre "Tous" par défaut :


![Doit mettre en évidence le filtre "Tous" par défaut](http://deyvesdion.fr/wiki/Capturet5.PNG)


* Doit mettre en surbrillance le filtre "Actif" lors du passage à la vue active :


![Doit mettre en surbrillance le filtre "Actif" lors du passage à la vue active](http://deyvesdion.fr/wiki/Capturet6.PNG)


* Devrait basculer tous les tâches vers terminés :


![Devrait basculer tous les tâches vers terminés](http://deyvesdion.fr/wiki/Capturet7.PNG)


* Devrait mettre à jour la vue :


![Devrait mettre à jour la vue](http://deyvesdion.fr/wiki/Capturet8.PNG)


* Devrait ajouter une nouvelle tâche au modèle :


![Devrait ajouter une nouvelle tâche au modèle](http://deyvesdion.fr/wiki/Capturet9.PNG)


* Devrait supprimer une entrée du modèle :


![Devrait supprimer une entrée du modèle](http://deyvesdion.fr/wiki/Capturet10.PNG)


