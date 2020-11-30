Here is a step-by-step process on how to install and run **TaskBoard** under **IIS** in a **Windows** environment. Provided by [@Zipelkopf](https://github.com/Zipelkopf)

1. Download and copy the **TaskBoard** installation folder in your **wwwroot**.

![image](https://cloud.githubusercontent.com/assets/21308710/18249420/fd87d01a-7375-11e6-9f97-08ded8d65d19.png)

2. Install PHP for ISS
![image](https://cloud.githubusercontent.com/assets/21308710/18250047/897f075c-7379-11e6-8243-ed4d50809f41.png)

3. Open IIS, right click on the **TaskBoard** folder and **Convert into Application** . The TaskBoard icon should change from a plain yellow folder into an app one.

![image](https://cloud.githubusercontent.com/assets/21308710/18249469/5e6530c6-7376-11e6-8bed-f99ae40819de.png)

4. Right click and **Edit Permissions** for the **api** folder. Be sure to grant full control to the **IUSR** user and the **IIS_ISURS** user group.

![image](https://cloud.githubusercontent.com/assets/21308710/18249531/ce239f38-7376-11e6-887d-179f6734851c.png)

5. If you cannot run the **install script** or you don't have the **vendor** folder under your TaskBoard one, then download the attached folder. 
[vendor.tar.gz](https://github.com/kiswa/TaskBoard/files/455143/vendor.tar.gz)

6. Install the module **URL Rewrite** for **IIS** because we need to import and convert the **.htaccess** files in IIS, in order to rewrite the requested URLs.
![image](https://cloud.githubusercontent.com/assets/21308710/18249694/c5ed818e-7377-11e6-91e3-5d854cda373a.png)

7. In IIS, go to the **api** folder, open URL Rewrite and click on **Import rules**
Copy and paste the following rules, taken and amended from the source **.htaccess** file. Be sure that **/TaskBoard/api/index.php** matches the location in your **wwwroot**.
```
ExpiresActive Off
RewriteEngine On
RewriteCond %{REQUEST_URI}::$1 ^(.*?/)(.*)::\2$
RewriteRule ^taskboard.db$ /TaskBoard/api/index.php [QSA,L]
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule ^(.*)$ /TaskBoard/api/index.php [QSA,L]
```
8. In IIS, go to the 2nd **slim** folder in the **vendor** one, open URL Rewrite and click on **Import rules**. Copy and paste the following rules, taken and amended from the source **.htaccess** file. 

![image](https://cloud.githubusercontent.com/assets/21308710/18250243/8fd3aea4-737a-11e6-97ea-f8277dd0d50d.png)

```
RewriteEngine On
# Some hosts may require you to use the `RewriteBase` directive.
# If you need to use the `RewriteBase` directive, it should be the
# absolute physical path to the directory that contains this htaccess file.
#
# RewriteBase /
```

That's all! 
Browse to your **localhost/TaskBoard** and enjoy!

![image](https://cloud.githubusercontent.com/assets/21308710/18250093/c88f1478-7379-11e6-8d26-c1c22af16818.png)