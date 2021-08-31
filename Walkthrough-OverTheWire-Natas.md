Welcome to the OverTheWire-Natas wiki!

Let's Begin with the CTF. Visit the https://overthewire.org/wargames/natas/ there you will see the details regarding the Natas. Now, Head on to the CTF you can see the below details when you visit the site. 
### Natas 0: 
url: http://natas0.natas.labs.overthewire.org/
username: natas0 (given)
password: natas0 (given)

Just visit the url and provide the credentials. You will be presented with a page. 
Steps: 
1. Right click on the white box of the page and go to inspect.
2. Check below the text you will see a commented line.
3. That's it, You will find the password in the commented line.

Solution: gtVrDuiDfck831PqWsLEZy5gyDz1clto

Now edit your url to http://natas0.natas.labs.overthewire.org/ to http://natas1.natas.labs.overthewire.org/
### Natas 1:
url: http://natas1.natas.labs.overthewire.org/
username: natas1
password: gtVrDuiDfck831PqWsLEZy5gyDz1clto

Here right click is disabled! So use keyboard shortcut to Ctrl+Shift+I (Chrome) open the web inspector. 
Steps:
1. Go to inspect by pressing CTRL+SHIFT+I
2. Check below the visible text i.e. "You can find the password for the next level on this page, but rightclicking has been blocked!". 
3. You can see a commented line which hold the password for the natas2.

Solution: ZluruAthQk7Q2MqmDeTiUij2ZvWy2mBi

### Natas 2:
url: http://natas2.natas.labs.overthewire.org/
username: natas2
password: ZluruAthQk7Q2MqmDeTiUij2ZvWy2mBi

Here you can see a page with text "There is nothing on the page".
Steps:
1. Right Click and Go to inspect
2. Below the visible text you can find an img tag which points to an image file. i.e. "<img src="files/pixel.png">"
3. Now you need to check the directory listing for the folder "files" i.e. http://natas2.natas.labs.overthewire.org/files/. You can see two files "pixel.png" and "users.txt". 
4. Open the users.txt 
Voila !! You can find the password for the natas3.
Solution: sJIJNW6ucpu6HPZ1ZAchaDtwd7oGrD14 

### Natas 3:
url: http://natas3.natas.labs.overthewire.org/
username: natas3
password: sJIJNW6ucpu6HPZ1ZAchaDtwd7oGrD14

Here also you can see a page with text "There is nothing on the page". Upon inspect there is a comment "No more information leaks!! Not even Google will find it this time...". 
So I thought for a second and looked for unusual things in the codes. I didn't find anything, then I check for any robots.txt. There it is a link to hidden folder.
Steps:
1. Open url http://natas3.natas.labs.overthewire.org/robots.txt
2. You will find a folder in disallowed. 
3. To access the hidden folder visit the url http://natas3.natas.labs.overthewire.org/s3cr3t
4. You can find the directory listing having a single file named "users.txt".
5. Open the file you will get the password for the next stage.

Solution: Z9tkRkWmpt9Qr7XrR5jWRkgOU901swEZ

### Natas 4:
url: http://natas4.natas.labs.overthewire.org/
username: natas4
password: Z9tkRkWmpt9Qr7XrR5jWRkgOU901swEZ

Message on screen
Access disallowed. You are visiting from "" while authorized users should come only from "http://natas5.natas.labs.overthewire.org/"

