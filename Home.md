Welcome to the ankhmantisconnector wiki!

# coucou
# Some links!

## VS2005

[SDK pour VS2005](http://sdrv.ms/Z9bDEL)

[point d'entrée MSDN pour plugin VS2005](https://msdn.microsoft.com/en-us/library/bb166439(v=vs.80).aspx)

[plugin pour compter des lignes pour VS2005](http://www.codeproject.com/Articles/13956/Line-Counter-Writing-a-Visual-Studio-Add)

[Comment faire un plugin VS 2005 2012](http://www.viva64.com/en/b/0174/)

## VS2008

[SP1](https://www.microsoft.com/fr-fr/download/details.aspx?id=10986)

[SDK pour VS2008](http://www.microsoft.com/en-us/download/details.aspx?id=21827)

## AnhkSVN
[Point d'extension du plugin AnhkSVNpour VS](https://ankhsvn.open.collab.net/wiki/Extensions)

[Code source de AnhkSVN](https://ctf.open.collab.net/sf/scm/do/listRepositories/projects.ankhsvn/scm?_sortby=repositoryList)

[une vidéo qui montre le plugin avec TeamForge](https://www.open.collab.net/nonav/community/desktops/wbt7/VisualStudio_Desktop_WhatsNew.htm?_=d)

## Mantis
[Connection à Mantis via WS machin chouette](http://www.optimatek.com/2012/06/mantisbt-par-soap/)

# Intégration du plugin

## VS2008
C:\Program Files\Microsoft Visual Studio 2008 SDK\VisualStudioIntegration\Tools\bin\RegPkg.exe /root:Software\Microsoft\VisualStudio\9.0 "/pkgdeffile:obj\Debug\AnkhMantisConnector.pkgdef" "D:\Ambroise\Développement\ankhmantisconnector\ankhmantisconnector\AnkhMantisConnector\bin\Debug\AnkhMantisConnector.dll" 
C:\Program Files\Microsoft Visual Studio 2008 SDK\VisualStudioIntegration\Tools\bin\RegPkg.exe /root:Software\Microsoft\VisualStudio\9.0 /ranu /codebase "D:\Ambroise\Développement\ankhmantisconnector\ankhmantisconnector\AnkhMantisConnector\bin\Debug\AnkhMantisConnector.dll" 
