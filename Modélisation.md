# Module
|champ|type|périmètre|help|
|--|--|--|--|
|titre|string|1..256|description courte du module|
|id|string|5|identification unique du module|
|lessons[]|array|0..N|détails des leçons|
|admin|string|1..256|id ou mail du responsable|
|active|boolean|true,false|le module est publié|


# Lesson
|champ|type|périmètre|help|
|--|--|--|--|
|titre|string|1..256|description courte du module|
|description|string|1..256|description courte du module|
|id|string|5|identification unique de la lesson|
|done|boolean|true,false,undefined|la lesson est terminée|
|activity|enum||chart(infographie), lesson(cours), audio(podcast), vidéo|type de lesson|
|state[chart].data|obj|{}|infographie|
|state[cours].data|obj|{}|cours à définir|
|state[video].title|string||nom de la video|
|state[video].url|string||url de la video|
|state[audio].title|string||nom du podcast|
|state[audio].url|string||url du podcast|



# user
|champ|type|périmètre|help|
|--|--|--|--|
|id|string|1..256|identifiant unique associé au device de l'utilisateur|
|name|string|1..256|pseudonyme de l'utilisateur|
|create|date|epoc|date de la première utilisation|
|update|date|epoc|date de la dernière utilisation|
|lessons[].id|string|1..256|identifiant de la lesson|
|lessons[].position|number|1..N|position|
|lessons[].module|string|1..256|identifiant du module|
|lessons[].update|date|epoc|dernier événement|

* l'état de l'utilisateur est conserver uniquement dans le device  

# event
|champ|type|périmètre|help|
|--|--|--|--|
|id|string|1..256|identifiant unique|
|name|string|1..256|nom de l'événement|
|...|...|1..256|...|

# config
|champ|type|périmètre|help|
|--|--|--|--|
|admin[]|string[]|1..N|liste des admins pour afficher des fonction supplémentaires|
|label[].id|string|1..256|id du label|
|label[].name|string|1..256|nom du label|
|label[].description|string|1..256|description du label|

* Par exemple; config.label.chart => (infographie,...), config.label.lesson => (cours,...), audio => podcast, video => vidéo
