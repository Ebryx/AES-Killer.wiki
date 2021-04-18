# AES Killer - Usage guide

### Demo App

For this usage guide, I'll be using the <a href="https://github.com/d3vilbug/demo-example-code-snippets/tree/master/AES_Killer-NodeJS-DemoApp" target=_blank>AES Killer - Demo App</a> where I have simulated all possible scenarios with different variation in request and response to cover maximum possible combination which could occur. I have simulated the below mention test cases

- Complete Request & Reponse request
- Specific Request Parameters and complete response
- Specific JSON Request parameters & complete response
- Specific Request and Response Parameters
- Override Request & Response - Form
- Override Request & Response - JSON

The application is sending back post data in response

#### Demp App Setup

Download the <a href="https://github.com/d3vilbug/demo-example-code-snippets/tree/master/AES_Killer-NodeJS-DemoApp" target=_blank>AES Killer - Demo App</a> and do the following

```bash
$ cd AES_Killer-NodeJS-DemoApp

// Install packages
$ npm install express
$ npm install body-parser
$ npm install crypto-js
$ npm install cors


// Start the server
$ node server.js
Express server started on port 3000 ...... 
```

The running app will look like this

<img src="https://i.imgur.com/uFzlumM.png">



I'll be using the following code snippet for the encryption and decryption in this demo where 

- Secret key is `aaaaaaaaaaaaaaaa` and its base64 is `YWFhYWFhYWFhYWFhYWFhYQ==`
- IV Parameter is `bbbbbbbbbbbbbbbb` and its base64 is `YmJiYmJiYmJiYmJiYmJiYg==` 
- As my Express server is running on localhost port 3000 so my host will be http://127.0.0.1:3000/

<img src="https://i.imgur.com/7gvIxLK.png">



### What AES Killer does

- The IProxyListener decrypt requests and encrypt responses, and an IHttpListener than encrypt requests and decrypt responses.
- Burp sees the decrypted traffic, including Proxy, Repeater, Intruder and Scanner, but the client/mobile app and server receive the encrypted version.



### AES Killer setup

Download the latest jar file from <a href="https://github.com/Ebryx/AES-Killer/releases" target=_blank>GitHub Release</a> and add it to Burp Extender.

<img src="https://i.imgur.com/LKYQMoj.png">



Now lets move towards the demo.





### Example 01 - Complete Request & Response Body
----

If we issue a request upon pressing a Login button, we can observer that application is sending complete request and response body encrypted.

<img src="https://i.imgur.com/dhv5qMM.png">



The configuration of AES Killer for this example is quite simple, all we need to do is following

- Input `Secret Key`, `IV Parameter` and `Host URL`
- Select `Complete Request Body` from Request Options
- Select `Complete Response Body` from Response Options
- Press **`Start AES Killer`** button as shown below and you will get a prompt with `AES Killer started !!!`



<img src="https://i.imgur.com/Cuxnhgb.png">



Now again send the request from our demo web app and go back to burp proxy where you can see the decrypted request under Edited request and decrypted response under Original response options. As upon fetching the request on proxy

- IProxyListener.processProxyMessage will decrypt the request's body and update the request with a decrypted body
- Before sending request to server, IHttpListener.processHttpMessage will encrypt the whole request's body and send the updated encrypted request to server
- On getting encrypted response IHttpListener.processHttpMessage will decrypt the response's body 
- IProxyListener.processProxyMessage will encrypt the decrypted request's body and update the request

So by using the above flow, we can see and tamper **clear text request** in **Burp Proxy, Repeater, Scanner, Intruder** while the AES Killer will handle the encryption on backend before sending it to Server and Application (Web / Mobile).  

<img src="https://i.imgur.com/yalMcsE.png">



We can send this decrypted request to Repeater for further testing

<img src="https://i.imgur.com/hPB0AG9.png">



Now we can also do brute forcing using intruder

<img src="https://i.imgur.com/EsIznh6.png">

<br>

<img src="https://i.imgur.com/ldIq7EK.png">

<br>

<img src="https://i.imgur.com/fDL9ez0.png">

<br>



### Example 02 - Specific Request Parameters and complete response
---

In this example, the application is sending encrypted request parameters to server and getting encrypted response

<img src="https://i.imgur.com/VLV2Lfi.png"> 



To get plain text traffic in such cases, please use the following configuration for AES Killer

- Input `Secret Key`, `IV Parameters` and `Host URL`
- Select `Complete Response Body` from `Response Options`
- Select `Specific Request Parameters` from `Request Options` and provide **parameter names** separated with space
- Press `Start AES Killer` 



<img src="https://i.imgur.com/c8pQEMg.png">



Now trying sending Login request again and you'll see the decrypted request and response in burp

<img src="https://i.imgur.com/yOR9y18.png">



We can use this decrypted request in Repeater, Scanner and Intruder, same as the previous case.







### Example 03 - Specific JSON Request parameters & complete response
----
In this example, we can see that the application is sending encrypted request parameters same as previous case but now the content type is JSON and burp API handle JSON parameters differently from normal Form or Multi-part content type.  In addition to that, this time the application is sending response in Plain Text without any Encryption.

<img src="https://i.imgur.com/Nj9kxVe.png">



The configuration of AES Killer for this example is exactly same as Example 02 but with a slight different in Response Options

- Input `Secret Key`, `IV Parameters` and `Host URL`
- Select `Ignore Response` from `Response Options` as there is no encryption implemented on response in this example
- Select `Specific Request Parameters` from `Request Options` and provide **parameter names** separated with space
- Press `Start AES Killer` 



<img src="https://i.imgur.com/COva3tF.png">



Lets move back to application and send request again

<img src="https://i.imgur.com/Cfa4IO2.png">



This time response in intact while AES Killer decrypted the JSON parameters in request.







### Example 04 - Specific Request and Response Parameters 
----

The application is sending encrypted parameters in JSON and also getting encrypted parameters in JSON body.

<img src="https://i.imgur.com/vCsYpxc.png">



The AES Killer configuration for such cases is as follow 

- Input `Secret Key`, `IV Parameters` and `Host URL`
- Select `Specific Response Parameters` from `Response Options` as provide response **parameter names** separated with space
- Select `Specific Request Parameters` from `Request Options` and provide request **parameter names** separated with space
- Press `Start AES Killer` 



<img src="https://i.imgur.com/8HVWZHf.png">



If we send request again from the demo web app, we'll be seeing the decrypted request and response parameters

<img src="https://i.imgur.com/RMbTR74.png">



The AES Killer will automatically encrypt the request before sending it to application or server, so we can pentest it however we want

 <img src="https://i.imgur.com/zYOQTVo.png">







### Example 05 - Override Request & Response (Variant-01)
----

In this example we have special case where the application is encrypting the whole request and than sending the encrypted string in data parameter. Also, application sending encrypted string is JSON parameter  response

<img src="https://i.imgur.com/w7EVQX7.png">



The AES Killer configuration for this type of scenarios is as below

- Input `Secret Key`, `IV Parameters` and `Host URL`
- Select `Specific Response Parameters` from `Response Options` as provide response **parameter name** separated with space and also select `Override Complete Response Body - JSON`
- Select `Specific Request Parameters` from `Request Options` and provide request **parameter name** separated with space and also select `Override Complete Request Body - Form`
- Press `Start AES Killer` 



<img src="https://i.imgur.com/bILppXv.png">



Send request again from the Demo App again and observe the Request and Response

<img src="https://i.imgur.com/JqohhEA.png">







### Example 06 - Override Request & Response (Variant-02)
----

In this example, the application behavior is inverse of Example 05 as shown below

<img src="https://i.imgur.com/L2iyGKn.png">



The AES Killer configuration for this type of scenarios is as below

- Input `Secret Key`, `IV Parameters` and `Host URL`
- Select `Specific Response Parameters` from `Response Options` as provide response **parameter name** separated with space and also select `Override Complete Response Body - Form`
- Select `Specific Request Parameters` from `Request Options` and provide request **parameter name** separated with space and also select `Override Complete Request Body - JSON`
- Press `Start AES Killer` 



<img src="https://i.imgur.com/GIUSkk6.png">



The Decrypted Request and Response is 

<img src="https://i.imgur.com/LnOW8g4.png">

