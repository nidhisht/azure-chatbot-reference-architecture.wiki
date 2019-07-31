# Index
[1. Create and Test Echo Bot locally](#Create-and-Test-Echo-Bot-locally)

[2. Create Azure resources](#Create-Azure-resources)

[3. Publish Bot to Azure](#Publish-Bot-to-Azure)

[4. Test Echo Bot in Web Chat](#Test-Echo-Bot-in-Web-Chat)

## Create and Test Echo Bot locally
[Top](#Index)

1. VS 2017 - New Project - Echo Bot (Bot Framework v4)
![](https://user-images.githubusercontent.com/42999787/62184826-61868300-b37d-11e9-8ccc-be5c2256e970.png)

2. Build & Run Project
![](https://user-images.githubusercontent.com/42999787/62186163-d3150000-b382-11e9-995d-d6e820ef3140.png)
![](https://user-images.githubusercontent.com/42999787/62186180-e32cdf80-b382-11e9-9f2a-480e6eb7d0d7.png)

3. Test on emulator
![](https://user-images.githubusercontent.com/42999787/62186200-f8a20980-b382-11e9-9fe3-d33d235a9a71.png)
![](https://user-images.githubusercontent.com/42999787/62186221-0fe0f700-b383-11e9-94f1-aa634877d1ee.png)

## Create Azure resources
[Top](#Index)

1. Go to Azure portal - Add new resource
![](https://user-images.githubusercontent.com/42999787/62187305-8b907300-b386-11e9-973f-e359272033b0.png)

2. Create Web App Bot
![](https://user-images.githubusercontent.com/42999787/62187308-8d5a3680-b386-11e9-93be-4ded65af39ce.png)

![](https://user-images.githubusercontent.com/42999787/62187559-63554400-b387-11e9-8b38-2c35b4607119.png)

4. Azure Resources
![](https://user-images.githubusercontent.com/42999787/62187563-66e8cb00-b387-11e9-9cbb-8454a763fce4.png)
![](https://user-images.githubusercontent.com/42999787/62187567-6bad7f00-b387-11e9-9b6c-db25dce32d5a.png)

#### Note: 
App Service - Bot project code to be published in app service. This provides an endpoint to be consumed in Bot service.

Web App Bot - Microsoft App ID and password are configured here. Channel registration to be done here.

## Publish Bot to Azure
[Top](#Index)

1. Web App Bot
![](https://user-images.githubusercontent.com/42999787/62189354-5a1aa600-b38c-11e9-916f-3b99cb5c38cb.png)

2. Web App Bot - Settings - Get Microsoft App ID
![](https://user-images.githubusercontent.com/42999787/62189347-58e97900-b38c-11e9-84b4-4fbedc08cc66.png)

3. Web App Bot - Get Microsoft App Password
![](https://user-images.githubusercontent.com/42999787/62189348-59820f80-b38c-11e9-91ef-12e1c41f50ea.png)
![](https://user-images.githubusercontent.com/42999787/62189349-59820f80-b38c-11e9-9b8a-c6dd602161fa.png)
![](https://user-images.githubusercontent.com/42999787/62189350-59820f80-b38c-11e9-8a0a-725dbef6209e.png)

4. Update AppSettings.Json in Echo Bot Project
![](https://user-images.githubusercontent.com/42999787/62189352-59820f80-b38c-11e9-8942-c4aa5f4b7532.png)

5. Publish the Bot project
![](https://user-images.githubusercontent.com/42999787/62189353-5a1aa600-b38c-11e9-99e8-391fbce25b33.png)

## Test Echo Bot in Web Chat
![](https://user-images.githubusercontent.com/42999787/62190073-1d4fae80-b38e-11e9-84ca-f8e2139ba5a1.png)


[Top](#Index)