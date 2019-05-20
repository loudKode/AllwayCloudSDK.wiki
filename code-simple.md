```vb.net
Public Class Form1

    Dim clnt As AllwayCloudSDK.IClient = New AllwayCloudSDK.AClient("94xxx-xxx-xxxx-xxxx-xxxx", "xxxx-xxx-xxx-xxx-xxx", "xxxxxxxxxxxx")


    Private Async Sub Button1_Click(sender As Object, e As EventArgs) Handles Button1.Click
        Dim RSLT = Await AllwayCloudSDK.GetToken.GET_LoginUser("userxxxx", "passxxxx")
        RichTextBox1.Text = RSLT.JSON.ToString
        DataGridView1.Rows.Add(RSLT.PROFILE.DisplayName, RSLT.PROFILE.TotalStorage, RSLT.PROFILE.UsedStorage, RSLT.SID, RSLT.UID)
    End Sub

    Private Async Sub Button2_Click(sender As Object, e As EventArgs) Handles Button2.Click
        Dim RSLT = Await clnt.List("tste/here") '(String.Empty)
        RichTextBox1.Text = RSLT.JSON.ToString
        For Each itm In RSLT.FilesFoldersList
            DataGridView1.Rows.Add(itm.name, itm.Path, itm.Ext, itm.Type, ISisFunctions.Bytes_To_KbMbGb.SetBytes(itm.size))
        Next
    End Sub

    Private Async Sub Button3_Click(sender As Object, e As EventArgs) Handles Button3.Click
        Dim RSLT = Await clnt.UserInfo()
        RichTextBox1.Text = RSLT.JSON.ToString
        DataGridView1.Rows.Add(RSLT.DisplayName, RSLT.TotalStorage, RSLT.UsedStorage, RSLT.Email, RSLT.PaymentPlan)
    End Sub

    Private Async Sub Button4_Click(sender As Object, e As EventArgs) Handles Button4.Click
        Dim RSLT = Await clnt.CreateNewFolder("/tste/002", "gogo")
        RichTextBox1.Text = RSLT.JSON.ToString
        DataGridView1.Rows.Add(RSLT.RESULT.ToString)
    End Sub

    Private Async Sub Button5_Click(sender As Object, e As EventArgs) Handles Button5.Click
        Dim frm As New DeQma.FileFolderDialogs.VistaOpenFileDialog With {.Multiselect = False}
        If frm.ShowDialog = DialogResult.OK AndAlso Not String.IsNullOrEmpty(frm.FileName) Then

            Dim UploadCancellationToken As New Threading.CancellationTokenSource()
            Dim progressIndicator_ReportCls As Progress(Of AllwayCloudSDK.ReportStatus) = New Progress(Of AllwayCloudSDK.ReportStatus)(Sub(ReportClass As AllwayCloudSDK.ReportStatus)
                                                                                                                                           Label1.Text = String.Format("{0}/{1}", ISisFunctions.Bytes_To_KbMbGb.SetBytes(ReportClass.BytesTransferred), ISisFunctions.Bytes_To_KbMbGb.SetBytes(ReportClass.TotalBytes))
                                                                                                                                           ProgressBar1.Value = CInt(ReportClass.ProgressPercentage)
                                                                                                                                           Label2.Text = If(CStr(ReportClass.TextStatus) Is Nothing, "Uploading...", CStr(ReportClass.TextStatus))
                                                                                                                                       End Sub)
            Await clnt.Upload(frm.FileName, AllwayCloudSDK.AClient.SentType.FilePath, IO.Path.GetFileName(frm.FileName), "tste/here", progressIndicator_ReportCls, Nothing, UploadCancellationToken.Token)
        End If
    End Sub

    Private Async Sub Button6_Click(sender As Object, e As EventArgs) Handles Button6.Click
        Dim RSLT = Await clnt.DeleteFile("/tste/here/vw88.jpeg")
        RichTextBox1.Text = RSLT.JSON.ToString
        DataGridView1.Rows.Add(RSLT.RESULT.ToString, ISisFunctions.Bytes_To_KbMbGb.SetBytes(RSLT.UsedStorage))
    End Sub

    Private Async Sub Button7_Click(sender As Object, e As EventArgs) Handles Button7.Click
        Dim RSLT = Await clnt.GetDownloadUrl("/tste/here/vw88.jpeg")
        RichTextBox1.Text = RSLT.JSON.ToString
        DataGridView1.Rows.Add(RSLT.RESULT.ToString, RSLT.FILE_NAME, RSLT.DOWNLOAD_LINK)
    End Sub

    Private Async Sub Button8_Click(sender As Object, e As EventArgs) Handles Button8.Click
        Dim RSLT = Await clnt.RenameFile("/tste/here/vw88.jpeg", "hogo.jpg")
        RichTextBox1.Text = RSLT.JSON.ToString
        DataGridView1.Rows.Add(RSLT.RESULT.ToString, RSLT.NEW_FILE_NAME, RSLT.OLD_FILE_NAME)
    End Sub

    Private Async Sub Button9_Click(sender As Object, e As EventArgs) Handles Button9.Click
        Dim RSLT = Await clnt.RenameFolder("/tste/here/003", "004")
        RichTextBox1.Text = RSLT.JSON.ToString
        DataGridView1.Rows.Add(RSLT.RESULT.ToString, RSLT.NEW_FILE_NAME, RSLT.OLD_FILE_NAME)
    End Sub
End Class
```