### debugEmail
`string` Email addres where error messages will be sent. Also, when `showDebug` is turned on, this address is used to send all other email to.

### showDebug
`boolean` Debug flag, can bu used throughout the application with `rc.config.showDebug` and by default is used to show a debug footer and trace output.

### ownerEmail
`string` This is the from-address for system emails.

### appIsLive
`boolean` Flag to switch the entire application into update mode, where the visitors not in the `debugIP` list will get a "Down for maintenance" message.

### debugIP
`string` Comma separated list of IP addresses for developer and test computers.

### datasource
`string` The main datasource used by the application.

### nukescript
`string` name of the SQL-script file which can contain any initialization SQL commands, like dummy data.

### webroot
`string` Base URL of the application, if left blank the application uses '/' as base.

### reloadpw
`string` Password used to reload the application through a query string argument `?reload=XXXX`

### disableSecurity
`boolean` Basically makes the application into a website. The `contact`. `securityrole` and `securityroleitem` tables are no longer used.

### fileUploads
`string` Absolute path to the file upload location `C:\MyFileUploadDir`

## Not yet functional:

### log
`boolean` Switch on logging capability of the application

### lognotes
`boolean` Switch on a mandatory note field, which needs to be entered on every save action.