# Module
> produit par un fichier JSON  

|champ|type|périmètre|help|
|--|--|--|--|
|title|string|1..256|titre du module|
|description|string|1..256|description courte|
|id|string|5|identification unique du module|
|lessons[]|array|0..N|détails des leçons|
|admin|string|1..256|id ou mail du responsable|
|published|boolean|true,false|le module est publié|
|colorpallette|enum|pink, cyan, ...|réf palette de couleur|


# Lesson
> produit par un fichier JSON  

|champ|type|périmètre|help|
|--|--|--|--|
|titre|string|1..256|titre de la leçon|
|description|string|1..256|description courte du module|
|id|string|5|identification unique de la lesson|
|completed|boolean|true,false|la leçon est terminée|
|activity|enum||chart(infographie), lesson(cours), audio(podcast), vidéo|type de lesson|
|cover.value?|asset|url|image/illustration de couverture|
|cover.type?|asset|string|image/illustration de couverture|
|state[chart].data|obj|{}|infographie|
|state[cours].data|obj|{}|cours à définir|
|state[video].title|string||nom de la video|
|state[video].url|string||url de la video|
|state[audio].title|string||nom du podcast|
|state[audio].url|string||url du podcast|



# user
> conservé dans l'appareil  

|champ|type|périmètre|help|
|--|--|--|--|
|id|string|1..256|identifiant unique associé au device de l'utilisateur|
|name|string|1..256|pseudonyme de l'utilisateur|
|create|date|epoc|date de la première utilisation|
|update|date|epoc|date de la dernière utilisation|
|lessons[].id|string|1..256|identifiant de la lesson|
|lessons[].state|enum|todo,doing,done|état de la leçon|
|lessons[].activity|enum|todo,doing,done|état de l'activité|
|lessons[].module|string|1..256|identifiant du module|
|lessons[].update|date|epoc|dernier événement|



# event
> conservé dans un service tiers

|champ|type|périmètre|help|
|--|--|--|--|
|update|date|epoc|timestamp de l'événement|
|module|string|1..256|nom du module|
|lesson|string|1..256|nom de la leçon|
|activity|boolean|true,false|activité effectuée|
|state|enum|todo,doing,done|état de la leçon|
|uid|string|1..256|identifiant de l'appareil|
|username|string|1..256|pseudo de l'utilisateur|


Définition des objectifs à mesurer pour chaque utilisateur,
1. Une leçon peut être : `todo`, `doing` ou `done`,
2. On peut refaire une leçon terminée, (comment gérer ce cas?)
3. L'activité d'une leçon peut être: `todo` ou `done`

Un événement à le format suivant: 
* `<module>.<lesson>(id, state, activity, uid, username, date)`

Le but est de pouvoir produire un entonnoir pour mettre en lumière l'usage 


# config
> produit par un fichier JSON  

|champ|type|périmètre|help|
|--|--|--|--|
|admin[]|string[]|1..N|liste des admins pour afficher des fonction supplémentaires|
|label[].id|string|1..256|id du label|
|label[].name|string|1..256|nom du label|
|label[].description|string|1..256|description du label|

* Par exemple; config.label.chart => (infographie,...), config.label.lesson => (cours,...), audio => podcast, video => vidéo
