# AttachmentMailer Help
[Errors](#errors)
## Process
1. Open up the Excel spreadsheet that contains the user data you want to send the mail to
* Select the rows you want to send to (You can use CTRL+Click to select non continuous lines.)  
![Spreadsheet selection](images/selectdata.png)
* Add MailMerge documents in the "Merged Documents" section
  * Browse to the document
  * Click Yes in Word
  * Give it an Attachment name you want to appear in the e-mail, like "Letter.pdf" or "{First} Letter.pdf" where "First" is the column name of the data you want to be replaced with.
  * Click Add
* Add already existing files you wish to attach in the "Attachments" section
  * Provide the Filename format of your files. For example, "{4}, {5} Letter.pdf" where 4 and 5 are the column numbers for "First name" and "Last Name" in your spreadsheet. To help, you can copy the filename of an existing file then replace the real data with the {ColumnNumber}
  * Browse to the folder that contains these files
  * Click Add
* Click the "Browse Outlook folders" button to navigate to the folder in Outlook you have created your template draft e-mail. This e-mail should be the only item in the folder (else the first item is used.)
* Add replacements that are to be made on the draft e-mail (for example to replace "Dear FirstName," with "Dear Bob,"
  * Placeholder should be a unique token such as "FIRSTN_TOK" or "ORGNAME_TOK", something that doesn't exist elsewhere in the mail
  * Insert the column number that should contain the replacement text
  * Click Add
* Insert the column number that contains the e-mail address for the destination
* Click "Update Preview"
* Check preview data to see if replacements/attachments are being detected correctly
 * Note: To preview Merge'd PDFs, follow the "Open Merge Folder" step.
 * Note: If you aren't using the existing file attachment feature, the "Attachment:" part of the preview will be blank. Likewise if you aren't using the replacements feature, the "Replacement" part of the preview will be blank. In the case where you are using neither, "preview" is mainly to make sure you have inputted the correct email field number.
* Click "Process Merge" if you have MailMerge documents added
* Click "Open Merge Folder" if you wish to check the generated Merged documents
* Click "Create Drafts" to create draft e-mails in your drafts folder
* Click "Send drafts" to send the drafts in your draft folder
  * You will need to do this step multiple times as only a limited amount will be sent each click

## Errors
* The 'Microsoft.ACE.OLEDB.12.0' provider is not registered on the local machine.
  * Please install http://www.microsoft.com/en-au/download/details.aspx?id=13255  
Select "AccessDatabaseEngine.exe" and install.
* External table is not in the expected format:
  * Try saving the mail merge spreadsheet as a different format