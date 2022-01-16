
# Configure SecureCloud
SecureCloud is easy to configure. All config files are stored in the `config` folder. <br>
To help you understand how to configure SecureCloud, here is an explanation of what file is for what:

- `file-extensions.conf`: Here are the file extensions stored in JSON format
- `hostname.conf`: The name of the SecureCloud is stored here. You can change it at any time
- `language.conf`: Here is the language configuration. You can switch between `german` and `english`
- `upload-path.conf`: The upload path is stored here. You can change it at any time

## File Extensions
The file extensions are stored in JSON format. 
The default configuration looks like this: <br>

    {
    ".txt",
    ".png",
    ".jpg",
    ".jpeg",
    ".pdf",
    ".xls",
    ".xlsx",
    ".odt",
    ".dotx",
    ".csv",
    ".pptx",
    ".webp",
    ".zip",
    ".tar"
    }

If you want to add a file extension, you have to put a "," after the last entry. Then put 2 of the so called "strings" there, and inside the strings you put your new file extension with a dot, like this:
`".deb"`

## Hostname
The hostname is a short chapter. You can simply delete the current entry in the file, and enter your desired hostname. Please make sure that you do not make the hostname too long, otherwise display errors may occur. Please do not open an issue if you have a display error from the hostname that is too long. Thanks

## Language
In the Language File you can change the display language of SecureCloud. Currently only English and German are available. We do not plan any further translations. 
You can enter `german` for German, or `english` for English in the file. 

## Upload Path
To change the upload path, you just need to delete the current entry, and specify the new path. Please make sure that you do not use `\` on Windows devices, use `/`, otherwise errors may occur. <br> <br>

**If you have any questions regarding the configuration files, please create an issue. Thanks**