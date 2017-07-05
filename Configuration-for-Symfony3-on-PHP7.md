# Installation de PHP afin qu'il soit exécutable depuis la console

Dans la modification de variables d'environnements Ajoutez le chemin menant jusqu'à votre exécutable PHP dans "Path" (C:\Devapp\wamp64\bin\php\php7.0.0\; par exemple). Ajoutez également l'extension ".PHP" dans "PATHEXT". Invite de commandes (En mode administrateur pour éviter un refus d'accès) Associer le type de fichier phpfile avec l'exécutable PHP : Testez le bon fonctionnement de PHP console en tapant : php –v. Des informations concernant la version PHP devrait apparaître.

## Configuration php.ini
Activer php_intl, php_openssl (PHP et Apache) (Normalement par défaut)
Short open tag désactivé (impossible selon applications) (Normalement par défaut)
Modifier date.timezone : date.timezone = Europe/Zurich

Ajouter xdebug.max_nesting_level=250
Modifier intl.error_level = 0
Il faut activer et configurer OpCache dans le but d'accélérer PHP (configuration conseillé sur php.net) :
zend_extension ="php_opcache.dll" (Attention au dossier d'extensions)

opcache.enable_cli=1
opcache.enable=1
opcache.memory_consumption=128
opcache.interned_strings_buffer=8
opcache.max_accelerated_files=4000
opcache.revalidate_freq=60
opcache.fast_shutdown=1
opcache.file_cache=C:\Devapp\wamp64\tmp\opcache (par exemple)
opcache.file_cache_fallback=1

Redémarrer tous les services pour que les changements soient tous adoptés.