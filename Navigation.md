# Landing & Welcome
* route : `/`
* state : anonymous
* data : config.json, {hash}.json (faut voir, peut être pour l'admin)
* transition : ...


# Home
* route : `/home`
* state : identified
* data : modules.json, localState(user)
* transition : ...

# Leçon
* route : `/home/module/:module_id/lesson/:lesson_id`
* state : identified
* data : modules.json, localState(user)
* transition : ...


# admin
* route : `/dashboard`
* state : identified
* data : localState(user), thirdpartyService(events)
* transition : none

# About
* route : `/about`
* state : anonymous
* data : config.json
* transition : ...
