1) Open the PowerShell Integrated Scripting Environment (ISE) or a PowerShell console on your computer.

2) Set the $env:EXTERNAL_DRIVE_LETTER variable to the letter of the external drive where you want to move the video files. For example:

Powershell
$env:EXTERNAL_DRIVE_LETTER = "E"

3) Set the $smtpServer and $smtpPort variables to the SMTP server and port of your email provider (e.g. "smtp.gmail.com" and 587 for Gmail).

powershell 
`$smtpServer = "smtp.gmail.com"`
`$smtpPort = 587

Set the $from and $to variables to the sender and recipient email addresses, respectively.

Copy code
$from = "sender@gmail.com"
$to = "recipient@gmail.com"

Set the $subject and $body variables to the subject and body of the email, respectively.

Copy code
$subject = "Video files moved"
$body = "All video files have been moved to the $destinationPath folder on the external drive."

Set the credentials for the SMTP server using the Get-Credential cmdlet.
Copy code
$credential = Get-Credential

Use the Get-Date cmdlet to get the current date and format it as a string.
Copy code
$date = Get-Date -Format "yyyy-MM-dd"

Use the New-Item cmdlet to create a new folder in the destination path with the current date as the name.
Copy code
New-Item -ItemType Directory -Path "$destinationPath\Videos $date"

Set the destination path for the new folder using the $destinationPath variable.
Copy code
$destinationPath = "$destinationPath\Videos $date"

Use the Get-ChildItem cmdlet to get a list of all video files in the C drive.
Copy code
$videoFiles = Get-ChildItem -Path "C:\" -Filter "*.mp4", "*.avi", "*.mkv", "*.mov" -Recurse

Use a foreach loop to iterate through the list of video files and move each file to the new folder using the Move-Item cmdlet.
Copy code
foreach ($file in $videoFiles) {
  Move-Item -Path $file.FullName -Destination $destinationPath
}

Use the Send-MailMessage cmdlet to send an email using the $smtpServer, $smtpPort, $credential, $from, $to, $subject, and $body variables.