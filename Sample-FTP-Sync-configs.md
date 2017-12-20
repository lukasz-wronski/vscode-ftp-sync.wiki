Sample configurations

## Authenticate via private SSH key, upload file to target on Save
 	

~~~~{
>     "remotePath": "/opt/somedir",
>     "host": "175.123.98.5",
>     "username": "joe",
>     "password": "",
>     "port": 22,
>     "secure": true,
>     "protocol": "sftp",
>     "uploadOnSave": true,
>     "passive": false,
>     "debug": false,
>     "privateKeyPath": "/home/joe/.ssh/id_rsa",
>     "passphrase": null,
>     "ignore": [
>         "\\.vscode",
>         "\\.git",
>         "\\.DS_Store"
>     ],
>     "generatedFiles": {
>         "uploadOnSave": false,
>         "extensionsToInclude": [],
>         "path": ""
>     } 	

~~~~
> }