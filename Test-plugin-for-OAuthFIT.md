# User_Factory_hook
Plugin si v [__init__.py](https://github.com/Hanyman8/OctoPrint-OAuthFIT/blob/master/octoprint_oauthfit/__init__.py) zavolá user factory hook, který vrátí instanci třídy OAuthbasedUserManager, která dědí ze třídy UserManager.

OAuthbasedUserManager je upravená výchozí FilebasedUserManager o metody addUser, a přidané a upravené metody z UserManager o login_user a check_password.

Přidané přihlašovací údaje ukládá do config2.yaml