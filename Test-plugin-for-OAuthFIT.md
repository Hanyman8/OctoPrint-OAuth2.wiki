# User_Factory_hook
Plugin si v [__init__.py](https://github.com/Hanyman8/OctoPrint-OAuthFIT/blob/master/octoprint_oauthfit/__init__.py) zavolá user factory hook, který vrátí instanci třídy [OAuthbasedUserManager](https://github.com/Hanyman8/OctoPrint-OAuthFIT/blob/master/octoprint_oauthfit/oauth_user_manager.py), která dědí ze třídy [UserManager](https://github.com/foosel/OctoPrint/blob/77753ca02602d3a798d6b0a22535e6fd69ff448a/src/octoprint/users.py).

OAuthbasedUserManager je upravená výchozí FilebasedUserManager o metody addUser, a přidané a upravené metody z UserManager o login_user a check_password. 

Přidané přihlašovací údaje ukládá do config2.yaml (uložen v ~/.octoprint/), abych měl jistotu, že se dá pracovat s údaji i jinak než s původním config.yaml. To bylo zároveň hlavní prací této dílčí části. Heslo se díky tomuto testu ukládá pouze v textové formě namísto původního hashování, jinak by mělo přihlašování pracovat stejně.

### Několik poznatků.
Z API se člověň přihlašuje pomocí metody login z [src/server/api/init](https://github.com/foosel/OctoPrint/blob/777c02135eeb256437081dfd81d1e0596b45ff4f/src/octoprint/server/api/__init__.py), která využívá právě UserManager, který jsem pomocí hooku vytvořil.