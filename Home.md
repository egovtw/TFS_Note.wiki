https://docs.microsoft.com/zh-tw/vsts/tfs-server/command-line/tfsconfig-cmd#remapdbs


TFSConfig RemapDBs /DatabaseName:ContosoMain\TeamDatabases;TFS_Configuration
    /SQLInstances:ContosoMain\TeamDatabases,Contoso2


PS C:\Program Files\Microsoft Team Foundation Server 15.0\tools> .\TFSConfig RemapDBs /DatabaseName:'TFS\MSSQLSERVER16;T
FS_Configuration' /SQLInstances:TFS\MSSQLSERVER16
傳送到檔案 C:\ProgramData\Microsoft\Team Foundation\Server Configuration\Logs\CFG_CFG_AT_1116_023227.log 的記錄
Microsoft (R) TfsConfig - Team Foundation Server 組態工具
Copyright (C) Microsoft Corporation. 著作權所有，並保留一切權利。

命令: remapDBs
Microsoft (R) TfsConfig - Team Foundation Server 組態工具
Copyright (C) Microsoft Corporation. 著作權所有，並保留一切權利。

已經成功重新設定 Team Foundation Server 組態。已執行以下動作:

名稱為 'TEAM FOUNDATION' 的主機已被指派新的連接字串。

名稱為 'DefaultCollection' 的主機已被指派新的連接字串。

名稱為 '********' 的主機已被指派新的連接字串。

名稱為 '********' 的主機已被指派新的連接字串。

名稱為 '********' 的主機已被指派新的連接字串。