# Git Package [PT BR] GitDependencyManagerWin OnGUI
## Campos&Propriedades
```c#
        private string versionTemp;
        private Vector2 scrollView1;
        private Vector2 scrollView2;
        private SearchRequest searches;
        private const string txt_refreshingList = "Refreshing List";
        private const string txt_refreshedList = "Refreshed List";

        private bool SearchRequestCompleted => searches == null;
```
## OnEnable()
O metódo inicia e define alguns processos.
```c#
        private void OnEnable() {
            EditorApplication.update += SearchRequestUpdate;
            EditorApplication.projectChanged += Refresh;
            Refresh();
        }
```
## OnDestroy()
Quando a janela de gerenciamento é fechado a lista de manifestos são descarregados para seus respectivos
arquivos .gpack.(exceto os manifestos externos)
```c#
        private void OnDestroy() {
            for (int I = 0; I < manifests.Count; I++)
                if (!manifests[I].manifest.IsExternal)
                    GitManifest.CreateEmpytGitManifest(
                        Path.GetDirectoryName(manifests[I].path),
                        JsonUtility.ToJson(manifests[I].manifest, true)
                        , Path.GetFileNameWithoutExtension(manifests[I].path));
        }
```
## Refresh()
Metódo responsavel por atualizar a lista de manifestos.
```c#
        private void Refresh() {
            GetAllGitManifest();
            indexTarget = indexTarget >= manifests.Count ? manifests.Count - 1 : indexTarget;
            RepostoryRegistrationList = new List<GitAddRequest>();
            if (manifests.Count > 0) {
                CreateRelatedPackagesList();
                CreateGitDependenciesList();
            }
            searches = Client.SearchAll(true);
        }
```
## SearchRequestUpdate
Esse metódo verifica quais manifestos são externos ou não.
```c#
        private void SearchRequestUpdate() {
            if (searches != null)
                if (searches.IsCompleted) {
                    PMPackageInfo[] infos = searches.Result;
                    for (int I = 0; I < manifests.Count; I++)
                        for (int J = 0; J < (infos == null ? 0 : infos.Length); J++)
                            if (manifests[I].manifest.name == infos[J].name &&
                                infos[J].source != PackageSource.Embedded) {
                                manifests[I].manifest.SetExternal();
                                break;
                            }
                    searches = null;
                    Repaint();
                }
        }
```