```yml
# FastLogin localization
# Project site: https://www.spigotmc.org/resources/fastlogin.14153
# Source code: https://github.com/games647/FastLogin
#
# You can access the newest locale here:
# https://github.com/games647/FastLogin/blob/main/core/src/main/resources/messages.yml
#
# You want to have language template? Visit the GitHub Wiki here:
# https://github.com/games647/FastLogin/wiki/English

# In order to split a message into separate lines you could just make a new line, but keep the '
# Example:
# bla: '&aFirst line
# Second line
# Third line'

# If you want to disable a message, you can just set it to an empty value.
# In this case no message will be sent
# Example:
# bla: ''

# ========= Shared (BungeeCord and Bukkit)   ============

# Switch mode is activated and a new cracked player tries to join, who is not namely allowed
switch-kick-message: '&4Na tento server sa môžu prihlásiť len originálne Minecraft účty'

# GameProfile activated premium login in order to skip offline authentication
add-premium: '&2Si pridaný na zoznam prémiových účtov'

# GameProfile activated premium login in order to skip offline authentication
add-premium-other: '&2Hráč bol pridaný na zoznam prémiových účtov'

# GameProfile is already set be a paid account
already-exists: '&4Už si na zozname prémiových účtov'

# GameProfile is already set be a paid account
already-exists-other: '&4Hráč už je pridaný na zoznam prémiových účtov'

# GameProfile was changed to be cracked
remove-premium: '&2Si odstránený zo zoznamu prémiových účtov'

# GameProfile is already set to be cracked
not-premium: '&4Nie si na zozname prémiových účtov'

# GameProfile is already set to be cracked
not-premium-other: '&4Hráč nie je na zozname prémiových účtov'

# Admin wanted to change the premium of a user that isn't known to the plugin
player-unknown: '&4Hráč nie je v databáze'

# Player kicked from anti bot feature
kick-antibot: '&4Prosím počkaj chvíľu!'

# ========= Bukkit/Spigot ================

# The user skipped the authentication, because it was a premium player
auto-login: '&2Si automaticky prihlásený'

# FastLogin attempted to auto register user. The user account is registered to protect it from cracked players
# If FastLogin is respecting auth plugin IP limit - the registration may have failed, however the message is still displayed
# The password can be used if the mojang servers are down, and you still want your premium users to login (PLANNED)
auto-register: '&2Bola vykonaná automatická registrácia s heslom: &7%password&2. Možno ho budeš chcieť zmeniť?'

# GameProfile is not able to toggle the premium state of other players
no-permission: '&4Nemáš na to oprávnenie'

# Although the console can toggle the premium state, it's not possible for the console itself.
# Because the console is not a user. (obviously, isn't it?)
no-console: '&4Nie si hráč. Nemôžeš SÁM SEBE zmeniť stav na prémium, keď si len v konzole'

# The user wants to toggle premium state, but BungeeCord support is enabled. This means the server have to communicate
# with the BungeeCord first which will establish a connection with the database server.
wait-on-proxy: '&6Posielanie požiadavky... (Nezabudni postupovať podľa návodu pre nastavenie BungeeCord)'

# When ProtocolLib is enabled and the plugin is unable to continue handling a login request after a requested premium
# authentication. In this state the client expects a success packet with an encrypted connection or disconnect packet.
# So we kick the player, if we cannot encrypt the connection. In other situation (example: premium name check),
# the player will be just authenticated as cracked
error-kick: '&4Vyskytla sa chyba'

# The server sends a verify-token within the premium authentication request. If this doesn't match on response,
# it could be another client sending malicious packets
invalid-verify-token: '&4Neplatný nonce token. Skontroluj, či používaš správnu adresu servera'

# The client sent no request join server request to the mojang servers which would proof that it's owner of that
# account. Only modified clients would do this.
invalid-session: '&4Neplatná relácia'

# The client sent a malicious packet without a login request packet
invalid-request: '&4Neplatná požiadavka'

# Message if the Bukkit isn't fully started to inject the packets
not-started: '&cServer ešte nie je úplne naštartovaný. Skús to znova'

# Warning message if a user invoked /premium command
premium-warning: '&c&lVAROVANIE: &6Tento príkaz by si mal použiť &llen&6 ak si vlastník plateného Minecraft účtu
Zadaj znova &a/premium&6 aby si to potvrdil'

# Invalid client public key that will be used in the future to send authenticated chat messages from clients
invalid-public-key: '&cNeplatný verejný kľúč klienta. Skús reštartovať hru.'

# ========= Bungee/Waterfall only ================================
```