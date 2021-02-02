# Landing & Welcome
* route : `/`
* state : anonymous
* data : config.json, <hash>.json (faut voir, peut être pour l'admin)


# Home
* route : `/home`
* state : identified
* data : modules.json, localState(user)

# Module
* route : `/home/:module`
* state : identified
* data : modules.json, localState(user)

# Leçon
* route : `/home/:module/:lesson`
* state : identified
* data : modules.json, localState(user)

# activité
* route : `/home/:module/:lesson/:activity`
* state : identified
* data : modules.json, localState(user)

# admin
* route : `/dashboard`
* state : identified
* data : thirdpartyService(events)


