# Axiom Notify 1.0.5 — Standalone integrations
## FR — Installation
Copier axiom_notify dans resources/[AXIOM]/[axiom-free]. Le ensure de catégorie existant suffit. Sinon ensure axiom_notify après le framework.  Remplacer html/images/logo.png (transparent par défaut) par votre PNG. Redémarrer la ressource après modification du config. Locale fr/en/es, Theme dark/light/amoled, Position top-right/top-left/top-center/bottom-right/bottom-left/bottom-center, Width en pixels, Duration en ms. MaxVisible et MaxQueue par position; DuplicateMs et RateLimit limitent le spam. Sound/Volume, ServerLogo et ProgressBar sont des interrupteurs globaux; les presets peuvent désactiver ou personnaliser les éléments autorisés. Couleurs #RRGGBB. Voir la configuration audio ci-dessous. Modifier ou copier une entrée Config.Presets, choisir un identifiant unique; enabled=false désactive le modèle. title accepte une chaîne ou une table fr/en/es. description, amount, badge et fields acceptent des variables {nom}. Les variables manquantes sont vides. showIcon indépendant du logo. Les événements RP doivent être reliés par exports; aucun événement métier automatique. Voir intégrations V1.0.5 ci-dessous.
## EN — Installation
Copy axiom_notify into resources/[AXIOM]/[axiom-free], or ensure axiom_notify after the framework.  Replace transparent html/images/logo.png with your server PNG. Restart after config edits. Locale fr/en/es; Theme dark/light/amoled; Position top/bottom-left/center/right; Width pixels; Duration milliseconds. MaxVisible/MaxQueue per position; DuplicateMs/RateLimit throttle spam. Sound/Volume, ServerLogo and ProgressBar are global switches; presets customize enabled elements. Colors #RRGGBB. See audio setup below. Copy/edit Config.Presets entries with unique keys; enabled=false disables. title accepts a string or fr/en/es table. description, amount, badge and fields support {variable}; missing values are blank. showIcon is independent. RP events require explicit integration. See V1.0.5 integrations below.
## ES — Instalación
Copia axiom_notify en resources/[AXIOM]/[axiom-free] o usa ensure axiom_notify después del framework.  Sustituye html/images/logo.png transparente por tu PNG. Reinicia tras editar config. Locale fr/en/es; Theme dark/light/amoled; Position top/bottom-left/center/right; Width píxeles; Duration milisegundos. MaxVisible/MaxQueue por posición; DuplicateMs/RateLimit limitan spam. Sound/Volume, ServerLogo y ProgressBar son controles globales; los modelos personalizan elementos activos. Colores #RRGGBB. Consulta la configuración de audio abajo. Copia o modifica Config.Presets con claves únicas; enabled=false desactiva. title acepta texto o tabla fr/en/es. description, amount, badge y fields aceptan {variable}; valores ausentes quedan vacíos. showIcon es independiente. Eventos RP requieren integración explícita. Consulta integraciones V1.0.5 abajo.
## API (client)
```lua
exports['axiom_notify']:NotifyPreset('fuel_low',{message='Carburant faible'},{showLogo=false,progressColor='#ef4444'})
exports['axiom_notify']:Notify({title='Garage',description='OK',color='#22c55e',duration=4000})
```
## API (server)
```lua
exports['axiom_notify']:NotifyPreset(source,'money_received',{amount='1000 $'})
exports['axiom_notify']:Notify(source,{title='Garage',description='OK'})
-- target -1 broadcasts; use only for public announcements.
```
## Tests
 Check logo, queue, sound, positions, translations, exports, F8 and resmon. V1.0.2 validated on ESX; V1.0.5 requires runtime regression testing. No database or external dependency.

## 1.0.2 — FR
Sauvegardez votre config et vos images avant remplacement complet. Reportez vos personnalisations dans le nouveau config. Supprimez les anciens sons livrés. Pour FiveManage, définissez `Config.ServerLogo.source = 'url'` et `Config.ServerLogo.url = 'https://...'` (lien public direct vers une image, sans jeton privé). `image` reste le fichier local de secours. En cas d'erreur ou de chargement distant supérieur à 2,5 s, le logo local prend le relais; si lui aussi échoue, aucun logo. `showLogo=false` masque les deux. Les clients téléchargent directement l'image distante. Le mode local reste le défaut.
Audio désactivé par défaut (`Config.Sound = false`). Aucun son fourni. Placez vos WAV/OGG/MP3 dans `html/sounds/`, activez `Config.Sound = true`, puis ajoutez `sound=true, soundFile='custom.ogg', volume=0.15` à un modèle. `Config.DefaultSound` permet un fichier par défaut; `sound=false` coupe un modèle. Redémarrez la ressource après ajout de fichiers. Les formats dépendent du navigateur NUI. ` Testez URL valide, URL inaccessible, logo masqué, silence par défaut et son personnalisé.
## 1.0.2 — EN
Back up your config and images before replacing the resource; merge your custom settings into the new config. Remove old bundled sounds. For FiveManage set `Config.ServerLogo.source = 'url'` and `Config.ServerLogo.url = 'https://...'` (direct public image URL, no private token). `image` remains the local fallback. On failure or a remote load exceeding 2.5 seconds, the local image is used; if it fails too, no logo is shown. `showLogo=false` hides both. Clients fetch the remote image directly. Local mode is the default.
Audio is off by default (`Config.Sound = false`); no sounds are bundled. Put WAV/OGG/MP3 files in `html/sounds/`, set `Config.Sound = true`, and add `sound=true, soundFile='custom.ogg', volume=0.15` to a preset. `Config.DefaultSound` sets an optional default; `sound=false` mutes a preset. Restart after adding files. Format support depends on NUI. ` Test valid and broken URLs, hidden logo, default silence and custom audio.
## 1.0.2 — ES
Haz una copia de la configuración e imágenes antes de sustituir el recurso; integra tus cambios en la nueva configuración. Elimina los sonidos antiguos incluidos. Para FiveManage usa `Config.ServerLogo.source = 'url'` y `Config.ServerLogo.url = 'https://...'` (URL pública directa de imagen, sin token privado). `image` es la imagen local de respaldo. Si falla la carga remota o supera 2,5 segundos, se usa la imagen local; si también falla, no se muestra logo. `showLogo=false` oculta ambos. Los clientes descargan directamente la imagen remota. El modo local es el predeterminado.
Audio desactivado por defecto (`Config.Sound = false`), sin sonidos incluidos. Coloca WAV/OGG/MP3 en `html/sounds/`, activa `Config.Sound = true` y añade `sound=true, soundFile='custom.ogg', volume=0.15` a un modelo. `Config.DefaultSound` permite un archivo predeterminado; `sound=false` silencia un modelo. Reinicia tras añadir archivos. Los formatos dependen de NUI. ` Prueba URL válida e inválida, logo oculto, silencio inicial y audio personalizado.

## 1.0.3 — FR
22 modèles essentiels. Les modèles métier, staff et accès spécifiques ont été retirés. Copier le modèle commenté à la fin de config.lua, décommenter et choisir une clé unique. Aucun menu ni commande de test livré. Les modèles ne détectent pas les événements de faim, argent, carburant ou inventaire automatiquement : appeler les exports depuis les ressources concernées. Standalone utilise les exports sans dépendance. Pour migrer, sauvegarder les réglages et recréer les modèles supprimés utilisés par vos scripts. Tester les exports depuis une ressource de développement externe.
## 1.0.3 — EN
22 essential presets. Job, staff and restricted-access presets removed. Copy the commented template at the end of config.lua, uncomment and choose a unique key. No test menu or command shipped. Hunger, money, fuel and inventory events are not detected automatically: call exports from the relevant resources. Standalone uses exports without dependencies. Back up settings and recreate removed presets used by your scripts. Test exports from an external development resource.
## 1.0.3 — ES
22 modelos esenciales. Se eliminaron los modelos de trabajos, administración y acceso restringido. Copia la plantilla comentada al final de config.lua, descomenta y elige una clave única. No se incluye menú ni comando de pruebas. Los eventos de hambre, dinero, combustible e inventario no se detectan automáticamente: llama a los exports desde los recursos correspondientes. Standalone usa exports sin dependencias. Guarda tus ajustes y recrea los modelos eliminados que utilicen tus scripts. Prueba los exports desde un recurso externo de desarrollo.


## 1.0.5 — FR
Un seul dossier. Aucun écouteur parallèle ESX/QB/OX. Pour ESX, le manifest déclare `provide 'esx_notify'` et expose Notify(type, durée, message, titre, position). Arrêter le serveur, sauvegarder et retirer l'ancien esx_notify (y compris le bridge V1.0.4) hors resources, retirer son ensure explicite, puis démarrer axiom_notify avant es_extended. Tester la résolution de l'alias sur votre artifact. Si ESX ne résout pas l'alias, utiliser la redirection explicite ci-dessous. Ne pas supprimer ox_lib. Si le patch AxiomDev précédent a été appliqué, restaurer ses sauvegardes avant ces étapes. Aucun remplacement automatique des fichiers tiers. Pour OX, la redirection ci-dessous remplace uniquement le chemin de notification, pas les autres fonctions. Les interfaces personnalisées, notifications GTA, help/textUI et appels NUI directs restent indépendants. Les positions centrales latérales OX reviennent à la position globale; styles CSS et sons natifs OX non importés. QB/Qbox: exports explicites, pas de remplacement automatique. Aucun son Axiom par défaut.
## 1.0.5 — EN
One resource only. No parallel ESX/QB/OX listeners. Manifest declares `provide 'esx_notify'` and exposes Notify(type, duration, message, title, position). Stop server, back up and remove original esx_notify (including V1.0.4 bridge) outside resources, remove its explicit ensure, start axiom_notify before es_extended. Test alias resolution on your artifact; if unsupported use explicit routing below. Keep ox_lib. Restore backups from any previous AxiomDev override patch first. No automatic third-party file edits. OX routing below changes only notifications. Custom UIs, GTA feed, help/textUI and direct NUI calls remain independent. OX center-side positions use global position; native CSS/audio not imported. QB/Qbox use explicit exports, no automatic replacement. Axiom audio off by default.
## 1.0.5 — ES
Un solo recurso. Sin escuchas paralelas ESX/QB/OX. El manifest declara `provide 'esx_notify'` y exporta Notify(tipo, duración, mensaje, título, posición). Detén el servidor, guarda y retira esx_notify original (incluido el puente V1.0.4) fuera de resources, elimina su ensure explícito e inicia axiom_notify antes de es_extended. Comprueba el alias en tu artifact; si falla usa la redirección explícita. Conserva ox_lib. Restaura primero las copias del parche AxiomDev anterior si se aplicó. No se modifican archivos externos automáticamente. La redirección OX solo cambia avisos. Interfaces propias, GTA, help/textUI y llamadas NUI directas siguen independientes. Posiciones laterales centrales OX usan la posición global; CSS y audio nativos no se importan. QB/Qbox requieren exports explícitos. Audio Axiom desactivado por defecto.
## Explicit routing / Redirection explicite / Redirección explícita
ESX archive 1.16.3: `es_extended/client/modules/ui/notifications.lua`, insert immediately inside ESX.ShowNotification, before original return. Keep original fallback and original esx_notify installed if alias fails (remove provide declaration in that case).
```lua
if GetResourceState('axiom_notify') == 'started' then
    return exports['axiom_notify']:NotifyESX(notifyType, length, message, title, position)
end
```
OX archive: `ox_lib/resource/interface/client/notify.lua`, insert immediately inside function lib.notify(data), before sound and SendNUIMessage. Restart server. Existing ox_lib:notify and defaultNotify use this function. Calls from resources using independent NUI or custom implementations are not covered.
```lua
if GetResourceState('axiom_notify') == 'started' then
    return exports['axiom_notify']:NotifyOx(data)
end
```
QB/Qbox explicit client calls:
```lua
exports['axiom_notify']:NotifyQB('Message', 'success', 5000)
exports['axiom_notify']:NotifyOx({title='Info', description='Message', type='info'})
```
Server: use Notify or NotifyPreset with player target as above. No test command included. Runtime checks: invalid ESX command, direct ESX export, ox_lib notify/defaultNotify after routing, no duplicate, silence, inventory, F8. Alias and runtime behavior are not validated in FiveM. Keep backups and revert if needed.
