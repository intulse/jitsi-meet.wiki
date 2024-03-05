# Prosody Plugins
## Using Token affiliation by Emrahcom
_https://github.com/jitsi-contrib/prosody-plugins/tree/main/token_affiliation_

Disable auto-ownership on Jicofo and let the module set the affiliations according to the token content.
```
hocon -f /etc/jitsi/jicofo/jicofo.conf \ set jicofo.conference.enable-auto-owner false 
```

using mod_token_affiliation.lua by emrahcom 
modifying jicofo to not automatically set the moderator for a meeting 
 
add  prosody plugin into "/usr/share/jitsi-meet/prosody-plugins"
```
cd /usr/share/jitsi-meet/prosody-plugins 
wget -O mod_token_affiliation.lua https://raw.githubusercontent.com/jitsi-contrib/prosody-plugins/main/token_affiliation/mod_token_affiliation.lua
```

Then open the prosody configuration file
```
sudo vim /etc/prosody/conf.d/meet.{domain}.cfg.lua
```

Component that points to "conference.meet.{domain}.com"
* add `"token_affiliation"` to the modules_enabled object
* add `"token_verification"` to the modules_enabled object

VirtualHost that points to "{jitsi-domain}" 
* add `"muc_lobby_rooms"` to the modules_enabled object

added a section of code to bypass affiliates in the mod_muc_lobby_rooms:394   
"Gkleinereva, post:8, topic:84774"
```
-- begin gkleinereva addition
        local context_user = event.origin.jitsi_meet_context_user;
        if context_user then
            if context_user["affiliation"] == "owner" then
                whitelistJoin = true;
            elseif context_user["affiliation"] == "moderator" then
                whitelistJoin = true;
            elseif context_user["affiliation"] == "teacher" then
                whitelistJoin = true;
            end
        end
        -- end gkleinereva addition
```