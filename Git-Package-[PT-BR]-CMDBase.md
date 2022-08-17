## CMDBase.cs
Á classe `CMDBase` serve para executar a interface de comando de linha do sistema operacional,<br/>
caso o GitPackage não encontrar sera necessário criar uma classe que herde `CMDBase`.<br/>
A propriedade `PathCMD` indica o caminho da interface de comando de linha.<br/>
A propriedade `OSPlatform` indica o sistema operacional alvo.<br/>
```c#
    //Exemplo
    public class CMDWin32 : CMDBase {
        private const string _path = @"C:\WINDOWS\system32\cmd.exe";
        public override string PathCMD => _path;
        public override PlatformID OSPlatform => PlatformID.Win32NT;
    }
```