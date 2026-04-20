# Rapport d'Audit Technique - LS(3).zip

## 1. Introduction

Ce rapport présente les résultats d'un audit technique du fichier `LS(3).zip` fourni. L'objectif est de comprendre la structure du logiciel, ses composants, ses dépendances et d'identifier d'éventuels mécanismes de protection ou de communication.

## 2. Structure du Fichier

Le fichier `LS(3).zip` a été extrait dans le répertoire `/home/ubuntu/audit_ls`. La structure des fichiers est la suivante :

```
/home/ubuntu/audit_ls
├── GS
│   ├── Config
│   │   └── MenuComponent.save
│   ├── Europe
│   │   └── AA.dll
│   ├── Resource
│   │   └── fonts
│   │       ├── fa-regular-400.ttf
│   │       ├── notosans-bold.vfont
│   │       ├── notosanskr-bold.vfont
│   │       ├── notosanskr-regular.vfont
│   │       ├── notosanssc-bold.vfont
│   │       └── notosanssc-regular.vfont
│   └── tier3
│       ├── Ezreal
│       │   └── module.lua
│       └── example-TwistedFate
│           ├── logic.lua
│           ├── menu.lua
│           └── module.lua
├── LS
│   ├── LS.dll
│   ├── LSRiot64.dll
│   ├── LS_Process.dll
│   ├── LSsys.dll
│   └── LSsys64.dll
├── LS.exe
└── LS_Settings.ini
```

Les composants principaux incluent un exécutable (`LS.exe`), plusieurs bibliothèques dynamiques (`.dll`), des fichiers de configuration (`.ini`, `.save`) et des scripts Lua (`.lua`).

## 3. Analyse des Binaires (LS.exe, LS.dll)

### 3.1. Protection Logicielle (VMProtect)

L'analyse des chaînes de caractères dans `LS.exe` et `LS/LS.dll` a révélé la présence de références à **VMProtect** [1]. VMProtect est un système de protection logicielle et de gestion des licences conçu pour protéger les applications contre le craquage, la rétro-ingénierie et la piraterie. La détection de ces chaînes (`4VmP`, `$tVmPs`, `vmp#uU`, `_pVmp`, `avMP`, `vmpA`, `}vMP`, `*rvMP`, `hVMp`, `.yAVMP>`) indique fortement que le logiciel est protégé par cette technologie.

### 3.2. Entropie des Fichiers

L'entropie des fichiers `LS.exe` et `LS/LS.dll` a été calculée :

*   `LS.exe`: Entropie de 7.916
*   `LS/LS.dll`: Entropie de 7.999

Une entropie proche de 8.0 bits par octet est un indicateur fort de données compressées, chiffrées ou obfusquées. Ceci est cohérent avec l'utilisation de VMProtect, qui utilise des techniques de chiffrement et de virtualisation pour protéger le code.

### 3.3. Dépendances Réseau

L'exécutable `LS.exe` importe la fonction `WinHttpGetIEProxyConfigForCurrentUser` de `winhttp.dll`. Cela indique que le logiciel a la capacité d'effectuer des communications réseau, potentiellement pour des mises à jour, des vérifications de licence ou d'autres interactions avec un serveur distant.

## 4. Analyse des Fichiers de Configuration

### 4.1. `LS_Settings.ini`

Ce fichier contient des paramètres de configuration de base :

```ini
[LS_Settings]
GameServer=Europe
UpdateServer=0
Core=Europe
EXE=LS.exe
ShowMessageBox=0
```

Les paramètres `GameServer` et `Core` sont définis sur `Europe`, suggérant une régionalisation ou une connexion à des serveurs spécifiques. `UpdateServer=0` pourrait indiquer que les mises à jour automatiques sont désactivées ou gérées différemment.

### 4.2. `MenuComponent.save`

Ce fichier semble être un fichier de configuration au format JSON (ou similaire) pour un composant d'interface utilisateur. Un extrait montre des paramètres pour un "CDTracker" :

```json
{
  "CDTracker": {
    "Enabled": {
      "PermaShowValue": false,
      "value": true
    },
    ...
}
```

Ceci est probablement lié à la configuration des éléments affichés dans le jeu ou l'application.

## 5. Analyse des Scripts Lua

Les scripts Lua trouvés dans `GS/tier3/example-TwistedFate/` (`logic.lua`, `menu.lua`, `module.lua`) semblent contenir la logique spécifique à des fonctionnalités du jeu, potentiellement des "mods" ou des "scripts" pour des personnages comme "TwistedFate" et "Ezreal" (personnages de League of Legends). Ces scripts définissent des actions, des calculs de mana et des raccourcis clavier pour des compétences.

Une recherche de termes liés à l'authentification ou aux licences dans ces scripts n'a pas révélé de mécanismes explicites de vérification de licence ou de clé. Les occurrences de "key" dans `menu.lua` sont liées à des raccourcis clavier pour des actions spécifiques dans le jeu (par exemple, `Gold key`, `Blue key`, `RED key`).

## 6. Conclusion

Le logiciel `LS.exe` et ses composants `LS.dll` sont protégés par **VMProtect**, ce qui rend l'analyse statique et la rétro-ingénierie considérablement plus difficiles. L'entropie élevée des binaires confirme cette protection. Le logiciel a des capacités réseau, potentiellement pour des vérifications de licence ou des mises à jour. Les scripts Lua gèrent la logique de jeu spécifique et ne semblent pas contenir de mécanismes d'authentification ou de licence directs.

Pour contourner le système de clé, il faudrait une analyse approfondie des mécanismes de VMProtect, ce qui est une tâche complexe de rétro-ingénierie logicielle et sort du cadre de cet audit technique général.

## 7. Références

[1] [VMProtect - Software Protection](https://vmpsoft.com/)
