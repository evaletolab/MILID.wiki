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

# Module (pas de page module :warning: )
* route : `/home/:module`
* state : identified
* data : modules.json, localState(user)
* transition : ...

# Leçon
* route : `/home/:module/:lesson`
* state : identified
* data : modules.json, localState(user)
* transition : ...

# activité (pas certain)
* route : `/home/:module/:lesson/:activity`
* state : identified
* data : modules.json, localState(user)
* transition : ...

# admin
* route : `/dashboard`
* state : identified
* data : localState(user), thirdpartyService(events)
* transition : none

