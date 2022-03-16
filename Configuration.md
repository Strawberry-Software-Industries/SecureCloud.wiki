
# Configure SecureCloud
SecureCloud is easy to configure. All config files are stored in the `config` folder. <br>
However, you can also configure SecureCloud easily through the interface. 
To help you understand how to configure SecureCloud, here is an explanation of what file is for what:

- `file-extensions.conf`: Here are the file extensions stored in JSON format
- `hostname.conf`: The name of the SecureCloud is stored here. You can change it at any time
- `language.conf`: Here is the language configuration. You can switch between `german` and `english`
- `upload-path.conf`: The upload path is stored here. You can change it at any time
- `upload-size.conf`: The max. upload size is stored here. You can change it any time

## File Extensions
The file extensions are stored in JSON format. 
The default configuration looks like this: <br>
```json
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
```

If you want to add a file extension, you have to put a "," after the last entry. Then put 2 of the so called "strings" there, and inside the strings you put your new file extension with a dot, like this:
`".deb"` <br> <br>
![image](https://user-images.githubusercontent.com/81520713/158692983-ba444419-ad1a-4b8f-a077-3536cb4c0280.png)


## Hostname
The hostname is a short chapter. You can simply delete the current entry in the file, and enter your desired hostname. Please make sure that you do not make the hostname too long, otherwise display errors may occur. Please do not open an issue if you have a display error from the hostname that is too long. Thanks <br> <br>
![image](https://user-images.githubusercontent.com/81520713/158692763-20aae048-7f7f-4509-803a-af7b72121777.png) <br>
![image](https://user-images.githubusercontent.com/81520713/158692919-85fd4bc9-b08e-482a-8525-62d8041c81e9.png)



## Language
In the Language File you can change the display language of SecureCloud. Currently only English and German are available. We do not plan any further translations. 
You can enter `german` for German, or `english` for English in the file. <br> <br>
![image](https://user-images.githubusercontent.com/81520713/158692640-66c0bbea-bcfc-400e-b03c-da4f552d4f07.png)


## Upload Path
To change the upload path, you just need to delete the current entry, and specify the new path. Please make sure that you do not use `\` on Windows devices, use `/`, otherwise errors may occur. <br> <br>
![image](https://user-images.githubusercontent.com/81520713/158693065-e4653078-75d3-4860-bef2-4c7d2f84c611.png) <br>
![image](https://user-images.githubusercontent.com/81520713/158693123-a8a2c578-d2a9-4513-85cc-8c1cf671fbee.png)

## Upload Size 
To change the upload size, you just need to delete the current size, and specify the new size (in mb). Please make sure that you don't write MB behind the integer. <br> <br>
![image](https://user-images.githubusercontent.com/81520713/158693177-89cceae5-7fa6-4064-ab2c-f5f34b4cd3e4.png) <br>
![image](https://user-images.githubusercontent.com/81520713/158693272-7690b85d-dfe9-429d-b3ac-07656bcd115d.png)


**If you have any questions regarding the configuration files, please create an issue. Thanks**