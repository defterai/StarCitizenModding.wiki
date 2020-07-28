### Location of localization text file

English language - `/data/Localization/english/global.ini`  
Other languages - `/data/Localization/<language>/global.ini`

### Format of localization text file
Game localization file is key value text file which used [UTF-8](https://en.wikipedia.org/wiki/UTF-8) encoding with [BOM](https://en.wikipedia.org/wiki/Byte_order_mark) in the file start.  
Each key is separated from value by `=` character and value separated from next key by [Newline](https://en.wikipedia.org/wiki/Newline) character (in original file used LF: Line Feed, U+000A)
In scope of localization process should be changed only value part of each line

### Special character sequences in value

Some sequences of characters are used by game for different purposes and should be not translated
* Special symbols: `\n` - newline
* Unnamed variables and tags (do not change order or delete them): `%ls`, `%s`, `%S`, `%i`, `%I`, `%u`, `%d`, `%[0-9.]*f`, `<[^>]*>`  
Example: `%ls, %.*f, %0.0f, <font color="#660099">, </font>, <b>, </b>`
* Named variables (order can be changed): `~[a-z]+\([^\)]*\)`  
Example: `~mission(Location), ~mission(Location3|Address)`
* Unknown purpose (please not remove them): `@`

Deals with conflicts:
* For show `\n` sequence in game just put additional `\` character before it - `\\n`
* For show any unnamed format character sequence in game (as example: `%s`) use second `%` character before it - `%%s`

There is two way localization of game texts
1. Use [Notepad++](https://notepad-plus-plus.org/) or other file editor applications
2. Use [smartCAT](https://www.smartcat.ai/) or other online tools for translation of imported file

### Using smartCAT for translation

Before use those Python script below please ensure you are install latest Python 3 with pip (python package manager)  

#### Install required python libraries
> python -m pip install pandas  
> python -m pip install xlrd  
> python -m pip install xlsxwriter

#### Use python scripts to import/export to/from smartCAT
1. Convert latest English `global.ini` file to **xlsx** format by `ini-to-xlsx.py` script  
> python ini-to-xlsx.py global.ini global.xlsx
2. Import result **xlsx** file inside smartCAT
3. Translate in smartCAT
4. Put in directory with scripts latest English `global.ini` and rename it to `global_ref.ini`
5. Download translation from smartCAT as **xlsx** file
6. Convert **xlsx** back to **ini** format by `xlsx-to-ini-with-ref.py` script (it also auto merge `global_ref.ini` with your translation)
> python xlsx-to-ini-with-ref.py global.xlsx global.ini
7. In case script report some important issues fix them in smartCAT and repeat steps 5-6
8. Copy result `global.ini` to `/data/Localization/<language>/` folder and test in game