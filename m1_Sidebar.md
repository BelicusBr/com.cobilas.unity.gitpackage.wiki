# Git Package [PT-BR]
##### Home
- [English](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki#welcome-to-the-comcobilasunitygitpackage-wiki)
- [PT-BR](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki#bem-vindo-ao-comcobilasunitygitpackage-wiki)
##### Informações
- [Instalação](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-Instalando-na-unity)
- [Classes](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-Classes)
- [Opções](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-Instru%C3%A7%C3%B5es)
##### CMDBase.cs
- [CMDBase](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-CMDBase)
- [Propriedades](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-CMDBase#propriedades)
- [GetOSCMDCustom()](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-CMDBase#getoscmdcustom)
- [GetAllCMDBase()](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-CMDBase#getallcmdbase)
- [CheckPlatformID()](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-CMDBase#checkplatformid)
##### GitManifest
- [GitManifest](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-GitManifest#gitmanifest)
- [GitDependencieItem](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-GitDependencieItem)
- [SetExternal()](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-GitManifest#setexternal)
- [CreateEmpytGitManifest()](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-GitManifest#createempytgitmanifest)
#### Partial GitDependencyManagerWin
- [GitAddRequest](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-GitAddRequest)
- [GitManifestItem](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-GitDependencyManagerWin-GitManifestItem)
###### GitDependencyManagerWin Init
- [Campos&Propriedades](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-GitDependencyManagerWin-Init#campospropriedades)
- [Init()](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-GitDependencyManagerWin-Init#init)
- [CreateFolderTemp()](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-GitDependencyManagerWin-Init#createfoldertemp)
###### GitDependencyManagerWin_Git.cs
- [Campos&Propriedades](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-GitDependencyManagerWin-Git#campospropriedades)
- [AddClient()](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-GitDependencyManagerWin-Git#addclient)
- [GetAllRepos()](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-GitDependencyManagerWin-Git#getallrepos)
- [RepoCacheExists(GitDependencieItem)](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-GitDependencyManagerWin-Git#repocacheexistsgitdependencieitem)
- [MoveRepo(GitDependencieItem)](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-GitDependencyManagerWin-Git#moverepogitdependencieitem)
- [DeleteFolder(string)](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-GitDependencyManagerWin-Git#deletefolderstring)
- [GetProcess(CMDBase)](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-GitDependencyManagerWin-Git#getprocesscmdbase)
###### GitDependencyManagerWin_GitManifest.cs
- [Campos&Propriedades](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-GitDependencyManagerWin-GitManifest#campospropriedades)
- [GetAllGitManifest()](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-GitDependencyManagerWin-GitManifest#getallgitmanifest)
- [LoadGitDependencieItem(List[GitDependencieItem], List[GitManifestItem])](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-GitDependencyManagerWin-GitManifest#loadgitdependencieitemlistgitdependencieitem-listgitmanifestitem)
###### GitDependencyManagerWin_OnGUI.cs
- [Campos&Propriedades](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-GitDependencyManagerWin-OnGUI#campospropriedades)
- [OnEnable()](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-GitDependencyManagerWin-OnGUI#onenable)
- [OnDestroy()](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-GitDependencyManagerWin-OnGUI#ondestroy)
- [Refresh()](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-GitDependencyManagerWin-OnGUI#refresh)
- [SearchRequestUpdate()](https://github.com/BelicusBr/com.cobilas.unity.gitpackage/wiki/Git-Package-%5BPT-BR%5D-GitDependencyManagerWin-OnGUI#searchrequestupdate)