

***
# Python
### Windows:
Hent Python3 (3.8) fra: [www.python.org](https://www.python.org)
[Version 3.8.6 - 64-bit] (https://www.python.org/ftp/python/3.8.6/python-3.8.6rc1-amd64.exe)
[Version 3.8.6 - 32-bit] (https://www.python.org/ftp/python/3.8.6/python-3.8.6rc1.exe)


Under installation vær sikker på at vælge: 
* Add Python to PATH
(for at kunne køre python.exe fra hvilket som helst placering på commando prompt’en)
* Disable Path Length
(for ikke at få fejl ved lange bibilioteks mapper/undermapper)

<font color='red'>test blue color font</font>
$\color{color-code}{your-text-here}$
**My Bold Text, in red color.**{: style="color: red; opacity: 0.80;" }




<!-- begin snippet: js hide: false console: true babel: null -->

<!-- language: lang-css -->

    a[href='red'] {
        color: red;
        pointer-events: none;
        cursor: default;
        text-decoration: none;
    }

<!-- language: lang-html -->

    <a href="red">Look, ma! Red!</a>

<!-- end snippet -->

### Linux (Debaian):
I terminal:

    sudo apt install python3 python3-pip python3-pygame python3-pyqt5 python3-tk
    pip3 install screeninfo

(Pakker der kræver binære biblioteker, installeres med **apt**. Rene python pakker installeres med **pip3**)

# Git
### Windows:
Download Git fra: [https://git-scm.com](https://git-scm.com)
[Version 2.28.0 64-bit](https://github.com/git-for-windows/git/releases/download/v2.28.0.windows.1/Git-2.28.0-64-bit.exe) 
[Version 2.28.0 32-bit](https://github.com/git-for-windows/git/releases/download/v2.28.0.windows.1/Git-2.28.0-32-bit.exe)

Under installation for Husk at sætte flueben ved PATH hvis ikke det allerede er det.

Genstart computeren pga PATH ændring

### Linux (Debian):
I terminal:

    sudo apt install git

# VSCode
### Windows:
Hent og installer vscode fra: [64-bit](https://aka.ms/win32-x64-user-stable) [32-bit](https://aka.ms/win32-user-stable)
* Vælg alle flueben under installationen. (åben fra bibliotek m.m.)

Genstart computeren endnu engang efter installattionen.

### Tjek systemvariabler, tilføj også script i roaming.

##### OBS. Efter seneste opdatering er python installeret (genvej til Windows Store) skal disables første.

Tjek i commandoprompt (Start->Kør "cmd.exe") where python
Hvis den viser at det er i et underbibliotek kaldet "WindowsApps" skal den disables:
Start->Apps og Funktioner ->Vælg: "Aliasser for appkørsel" -> Slå python.exe og python3.exe fra


* Win key->Skriv "varia" og vælg "Redigere Systemvariabler"->Klik på "Miljøvariabler" 
kontroller PATH og indsæt "
* * C:\Users\BRUGERNAVN\AppData\Local\Programs\Python\Python37\
* * C:\Users\BRUGERNAVN\AppData\Local\Programs\Python\Python37\Scripts

* Indsæt herefter ny:  (UDSKIFT BRUGERNAVN Med dit eget :+1: )
* * C:\Users\BRUGERNAVN\AppData\Roaming\Programs\Python\Python37\
* * C:\Users\BRUGERNAVN\AppData\Roaming\Programs\Python\Python37\Scripts

Genstart computeren endnu engang 
_(der er en nemmere måde, men den har jeg ikke pt :-) )_

### VSCode opsætning
Åben VSCode og lad den starte op..
Gå til "Marketplace" og installer Python Tilføjelsen.

I terminal vinduet skrives følgende kommando:
   
    pip3 install pygame PyQt5 PyQtWebEngine requests config --user
    python -m pip install -upgrade pip --user

### Linux (Debian)
Installer visual studio code, fra software installer

Start visual studio code

tryk [ctrl] + P og indsæt teksten:  ext install ms-python.python

Luk VSC og genstart den.



# Arbejdsmappe
Lav en ny mappe på skrivebord kaldet ”CP-Helsinge”
(højreklik → ny → mappe)

I VSCode, åben mappen "CP-Helsinge"
Åben et terminal vindue, [terminal] -> [new termianl]
Skriv: 

    
    git clone https://github.com/cp-helsinge/CP-Helsinge.git
    git clone https://github.com/cp-helsinge/2020-2.git
    git clone https://github.com/cp-helsinge/2020-2-game.git



# Git opsætning
Fra Commandoline/eller terminal i vscode
    
    git config --global user.email "din@email.her"
    git config --global user.name "dit_git_navn"
    git config --global user.password "dit_password"


