```vb.net
Function UserInfo() As Task(Of JSON_PROFILE)
Function List(Path As String, Optional SortBy As AwCutilities.SortByEnum? = AwCutilities.SortByEnum.dir) As Task(Of JSON_List)
Function CreateNewFolder(DestinationFolder As String, FolderName As String) As Task(Of JSON_CreateNewFolder)
Function Upload(FilePath As Object, TheFileType As AClient.SentType, FileName As String, DestinationFolder As String, Optional ReportCls As IProgress(Of ReportStatus) = Nothing, Optional _proxi As ProxyConfig = Nothing, Optional token As Threading.CancellationToken = Nothing) As Task
Function DeleteFile(DestinationFile As String) As Task(Of JSON_DeleteFile)
Function DeleteFolder(DestinationFolder As String) As Task(Of JSON_DeleteFile)
Function GetDownloadUrl(DestinationFile As String) As Task(Of JSON_GetDownloadUrl)
Function GetMultipleDownloadUrl(DestinationFiles As List(Of String)) As Task(Of Dictionary(Of String, String))
Function DownloadFile(FileUrl As String, FileSaveDir As String, FileName As String, Optional ReportCls As IProgress(Of ReportStatus) = Nothing, Optional _proxi As ProxyConfig = Nothing, Optional TimeOut As Integer = 60, Optional token As Threading.CancellationToken = Nothing) As Task
Function DownloadFileAsStream(FileFullPath As String, Optional ReportCls As IProgress(Of ReportStatus) = Nothing, Optional _proxi As ProxyConfig = Nothing, Optional TimeOut As Integer = 60, Optional token As Threading.CancellationToken = Nothing) As Task(Of IO.Stream)
Function RenameFile(DestinationFile As String, NewName As String) As Task(Of JSON_Rename)
Function RenameFolder(DestinationFolder As String, NewName As String) As Task(Of JSON_Rename)
```