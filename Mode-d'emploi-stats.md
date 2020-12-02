## Matomo 

Lien vers l’espace SignalConso sur Matomo :
https://stats.data.gouv.fr/index.php?module=CoreHome&action=index&idSite=78&period=day&date=yesterday#?idSite=78&period=day&date=yesterday&segment=&category=Dashboard_Dashboard&subcategory=1

Matomo est un logiciel libre et gratuit d’analyse d’audience des sites Web. Il nous permet de suivre les données d’usage du site. 

Des filtres permettant, quelque soit la page sur laquelle on se trouve, d’afficher des données en sélectionnant certains segments de population, certaines périodes etc. 

* **Tableau de bord :** La page d’accueil met en avant des données globales d’audience, en temps réel. 

* **Visiteurs :** Cette rubrique permet d’avoir des informations sur les visiteurs telles que les “devices” qu’ils utilisent, depuis que zone géographique se connectent-ils, quelles pages visitent-ils, combien de temps y passent-il…? 

* **Comportements :** Cette rubrique permet de rentrer davantage dans le détail des actions effectuées par les visiteurs sur le site. 
Ce que nous utilisons le plus parmi ces pages sont les Événements. Les événements sont les actions qui composent la visite d’un utilisateur. La valeur renseignée dans la colonne de droite est le nombre d'occurrences. Les événements sont caractérisés par trois éléments : 
Catégorie d’événement
Actions de l'événement
Nom d’événement

* **Acquisition et Marché :** non utilisés à ce jour

* **Objectifs :** 
Nous créons des objectifs personnalisés afin de suivre certains événements. 
Les objectifs “permanents” représentent le funnel de transformation des consommateurs : 
* * Catégorie sélectionnée
* * Sous-catégorie sélectionnée
* * Description validée
* * Informations consommateur
* * Informations entreprise
* * Signalement validé 

Les objectifs “temporaires” peuvent permettre de suivre les AB tests. Exemple, pendant le mois de mai, nous avons suivi les tests SVE. 

Le suivi des stats : les données tirées de Matomo nous permettent notamment d’alimenter le tableau de bord de suivi.  


## Mon Avis Numérique 

Mon Avis Numérique donne une image de la satisfaction globale des utilisateurs sur le produit. Ils peuvent répondre au sondage lorsqu’ils reçoivent le mail de clôture de leur signalement. 

Se connecter sur https://observatoire.numerique.gouv.fr/Demarches/2071#statistics-tab avec son compte Mon Avis Numérique. 

## Fichier de stats

**Tableau Impact 3 :** Les données viennent de notre base de données. On fait tourner un script de requêtes sur notre base. Il suffit donc de reprendre directement les données depuis le fichier fourni par les devs. 

**Tableau Impact 2 :** Les données viennent de notre base de données. On fait tourner un script de requêtes sur notre base. Il suffit donc de reprendre directement les données depuis le fichier fourni par les devs. 

**Tableau Parcours signalement :** les données viennent de Matomo. Aller les chercher dans la rubrique Objectifs en filtrant sur la période de temps souhaitée. Chaque étape du funnel correspond à un objectif défini. Il faut prendre directement le taux de conversion indiqué en pourcentage. 

**Tableau Impact 1 :** Les données viennent de notre base de données. On fait tourner un script de requêtes sur notre base. Il suffit donc de reprendre directement les données depuis le fichier fourni par les devs. 

Le reste des données peut-être récupéré directement sur le site https://signalconso.beta.gouv.fr/stats. 

## Point stats de fin de mois

Chaque fin de mois, nous organisons un point stats, préparé et animé par un•e chargé•e de déploiement. 
Ce point stats se base sur une présentation gg slides alimentée par le tableau de suivi. 
Toutes les fins de mois donc, le ou la chargé•e de déploiement met à jour le tableau de suivi ainsi que le support gg slides. 
Ce support est ensuite communiqué aux partenaires. 