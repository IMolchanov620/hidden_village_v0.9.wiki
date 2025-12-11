# Setting up a firebase account with the Hidden Village: A Step-by-Step Guide
### Step 1
Open https://firebase.google.com/ and select "Go to console" from the menu at the top right corner of the page. You will be prompted to log into your Google account.
![FB1](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/37127090-b5a3-4c96-9058-5176e2471bc1)

### Step 2
You will need to start a new project after logging in. The "Create a project" button will take you to a screen where you may give your project a name. (If you have already created a project you may skip this step.) 
![FB2](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/32dd074c-bc22-43ee-b8c2-ef67c1b83282)

### Step 3
After entering your project, go to the left side of the screen and select the "build" icon, see "Realtime Database" and select it.  
![Update1](https://github.com/user-attachments/assets/3c794b98-aacf-49af-9e84-93bc68b436e5)

### Step 4
Once Realtime Database has been chosen, select the "Create Database" button as seen in the figure below. (If you have a Realtime database created already you can skip to step 8.) 
![Update 3](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/049e2fa4-a636-4116-94cc-cf7503683edf)

### Step 5 
Click the "Next" button when the set up database box displays.  
![Update 4](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/b06b4c72-ce8b-49ae-89e6-c0882849f4b8)

### Step 6 
Ensure that the "Start in locked mode" option is selected on the pop-up's left side. Once this is chosen, click the "enable" button in the popup's bottom right corner.  
![Update5](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/4c44ea0c-38a9-4b44-860e-81ed871556f1)

### Step 7 
After setting up the database select the "Rules' button.  
![fb](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/04668ffc-034a-4ff2-8136-907e5e6f1211)

### Step 8
Inside of rules change the values to the following:
```python
{
  "rules": {
    ".read": "auth != null",
    ".write": "auth != null"
  }
}
```

### Step 9
Once the Realtime database is created, Select the "Project settings" icon on the lefthand side of the screen.  
![fb 3](https://github.com/user-attachments/assets/db304e5f-bbd9-45f0-bf39-2b610fab3e7a)

### Step 10
After selecting the icon click on the "Project settings" button as seen below.  
![Update 7](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/5ec4e92c-0574-41c6-8e84-d0312dc06acc)

### Step 11
After entering the project settings, scroll down to the "your apps" section. Once you see the "your apps" section click on the symbol circled in red on the image below. 
![Update 8](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/950ba2ff-2542-4b71-8e41-1b6ab33f4755)

### Step 12
After clicking on this icon, you must give your Firebase app a nickname. You will click the "register app" icon after giving this app a nickname, as illustrated in the image below. 
![FB6](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/3214a2a5-6238-4890-b4f4-4a873e78d612)

### Step 13
After registering the app scroll down and select the "continue to console" button as displayed in the image below. 
![FB7](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/7adc7d87-5b9a-4172-8254-87d3857e1851)

### Step 14
After creating your firebase app open The hidden Village in VS Code on your computer. Once The Hidden Village is open in VS Code, select the new file icon as it is displayed in the image.  After you have selected the new file icon name the new file ".env" 
![FB8](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/b82cd080-9e1c-483d-b687-d69c8cd7bc55)

### Step 15
The new file should appear on the left side of the screen after being given its name ".env" as shown in the image below.  
![FB13](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/acd67e55-63b5-4957-a7b1-3f627a2e5ba9)

### Step 16
Click the ".envexample" file on the left side of the screen. When you click it, the screen in the picture should appear. Once you see this, copy lines 1 through 7 in the ".envexample" file.  
![FB9](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/673fa7fb-73cb-484a-9023-33c64d061e0f)

### Step 17
Open the ".env" file after copying lines 1 through 7 from ".envexample". Paste these lines into the ".env " file. If done correctly it should appear the same as the photo below. 
![FB10](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/e9a85098-08a7-42a6-9800-e6841b4e476e)

### Step 18
Reopen Firebase on your web browser. Go to your project settings (see steps 3 and 4) after entering Firebase. Scroll down to the app you created once you're in the settings. Once you've located your app, copy and paste the green text circled in red into the ".env" file in Visual Studio Code. When copying and pasting it is important that you don't copy the commas into the ".env"file.  
![Update 9](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/2ba443ca-877e-4273-aa42-3d6d752c0c11)

### Step 19
Your ".env" file should resemble the one in the photo if you correctly copied and pasted it (although the values in your ".env" file will differ). Your firebase connection is complete if it appears to be similar to the one in the picture below. As mentioned in the previous step, but to ensure it's done, make sure that this .env file is free of commas. 
![Screenshot 2023-11-10 114900](https://github.com/JThoe26/hidden_village_v0.4/assets/112585010/4e45e6f6-ac3a-4f10-9a86-c102bea17a7f)


You have completed the firebase configuration!

