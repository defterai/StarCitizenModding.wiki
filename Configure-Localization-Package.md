Configure localization package can be done in two different places.

### Configure game

Add language configurations to `data/system.ini` to use your custom language or other game options by default

Example:
> sys_languages=english, russian  
> g_language=russian  
> g_languageAudio=english

where `russian` is language name

All available options for localization you can found in documentation - [[Game Configuration Files|Game-Configuration-Files]]

### Configure core module

Core module is part of modding environment which allow us to configure some additional options needed for localization or other modding
It have own configuration file - `data/config.xml` which should be used to enable some additional features etc.

More information about it you can found in documentation - [[Modding Configuration Files|Modding-Configuration-Files]]
