``` YAML
# FastLogin localization
# Project site: https://www.spigotmc.org/resources/fastlogin.14153
# Source code: https://github.com/games647/FastLogin
#
# You can access the newest locale here:
# https://github.com/games647/FastLogin/blob/master/core/src/main/resources/messages.yml
#
# You want to have language template? Visit the Github Wiki here:
# https://github.com/games647/FastLogin/wiki/English

# In order to split a message into separate lines you could just make a new line, but keep the '
# Example:
# bla: '&aFirst line
# Second line
# Third line'

# If you want to disable a message, you can just set it to a empty value.
# In this case no message will be sent
# Example:
# bla: ''

# ========= Shared (BungeeCord and Bukkit)   ============

# Switch mode is activated and a new (non-whitelist) cracked player tries to join
switch-kick-message: '&4Nur Spieler mit gekauftem (Premium) Minecraft dürfen diesen Server betreten.'

# Player activated premium login in order to skip offline authentication
add-premium: '&2Zur Liste der Premium-Spieler hinzugefügt.'

# Player activated premium login in order to skip offline authentication
add-premium-other: '&2Der Spieler wurde zur Premium-Liste hinzugefügt.'

# Player is already set be a paid account
already-exists: '&4Du bist bereits auf der Premium-Liste.'

# Player is already set be a paid account
already-exists-other: '&4Dieser Spieler ist bereits auf der Premium-Liste.'

# Player was changed to be cracked
remove-premium: '&2Aus der Premium-Liste entfernt.'

# Player is already set to be cracked
not-premium: '&4Du befindest dich nicht in der Premium-Liste.'

# Player is already set to be cracked
not-premium-other: '&4Dieser Spieler ist nicht in der Premium-Liste vorhanden.'

# Admin wanted to change the premium of a user that isn't known to the plugin
player-unknown: '&4Dieser Spieler ist nicht in der Datenbank.'

# ========= Bukkit/Spigot ================

# The user skipped the authentication, because it was a premium player
auto-login: '&2Automatisch angemeldet'

# The user was auto registered on the first join. The user account will be registered to protect it from cracked players
# The password can be used if the mojang servers are down and you still want your premium users to login (PLANNED)
auto-register: |-
 &2Automatisch mit Password registriert: %password
 &7Es ist empfoglen dies zu ändern.

# Player is not able to toggle the premium state of other players
no-permission: '&4Keine Berechtigung'

# Although the console can toggle the premium state, it's not possible for the console itself.
# Because the console is not a user. (obviously, isn't it?)
no-console: '&4Du bist kein Spieler! Du kannst den Premium-Status für die Konsole nicht ändern.'

# The user wants to toggle premium state, but BungeeCord support is enabled. This means the server have to communicate
# with the BungeeCord first which will establish a connection with the database server.
wait-on-proxy: '&6Anfrage wird versendet...'

# When ProtocolLib is enabled and the plugin is unable to continue handling a login request after a requested premium
# authentication. In this state the client expects a success packet with a encrypted connection or disconnect packet.
# So we kick the player, if we cannot encrypt the connection. In other situation (example: premium name check),
# the player will be just authenticated as cracked
error-kick: '&4Ein Fehler ist aufgetreten.'

# The server sends a verify token within the premium authentication request. If this doesn't match on response,
# it could be another client sending malicious packets
invalid-verify-token: '&4Ungültiges Token'

# The client sent no request join server request to the mojang servers which would proof that it's owner of that
# account. Only modified clients would do this.
invalid-session: '&4Ungültige Sitzung'

# The client sent a malicious packet without a login request packet
invalid-requst: '&4Ungültige Anfrage'

# Message if the bukkit isn't fully started to inject the packets
not-started: '&cDer Server ist noch nicht vollständig gestartet. Bitte erneut versuchen.'

# Warning message if a user invoked /premium command
premium-warning: '&c&lWARNUNG: &6Dieser Befehl sollte nur benutzt werden, wenn du ein Eigentümer dieses bezahlten (Premium) Minecraft-Kontos bist!'

# ========= Bungee/Waterfall only ================================


```