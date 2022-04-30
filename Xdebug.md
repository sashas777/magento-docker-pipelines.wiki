## Configure PHPStorm
1. PHP Servers
File Settings->Languages and Frameworks->PHP Servers
Add a new server with the following information:
 -Server Name: magento (This should be always magento)
- Click Checkbox “Shared”
- Host: your website host
- Port: 8080
- Debugger: XDebug
- Apply Checkbox “Use Path Mappings” and map the host Magento folder to the absolute path on the server: /var/www/magento2/
- OK to save changes
![image](https://user-images.githubusercontent.com/6912470/166099126-3c3adb32-94ba-4b4f-b5fc-801a67d7dc8c.png)

2. PHP Debug
Select File Settings->Languages and Frameworks->PHP Debug

![image](https://user-images.githubusercontent.com/6912470/166099165-5f62a375-b3c9-4d90-96ee-5c8a105710fe.png)

3. Listen for Incoming Connections

![image](https://user-images.githubusercontent.com/6912470/166099174-3f82d143-b92e-4ea4-8798-042e135b9a8d.png)
