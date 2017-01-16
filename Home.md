# Jetlink Android SDK
![Jetlink](https://app.jetlink.io/Assets/custom/img/jetlink_logo.png)

# JetLink Android SDK Integration Steps
### 1. Add dependencies to our app module's Gradle file. (project/app/build.gradle)

```
dependencies {
    compile ('com.veslabs.jetlink:jetlinklibrary:1.0.7@aar')
    compile 'com.squareup.retrofit:retrofit:1.9.0'

}
```




### 2. Initialize JetLink

Add the following to your app's launcher activity’s onCreate() method. Please ensure JetLink.init() is invoked before you use any feature of JetLink SDK. 
Don't forget to replace the <YOUR-APP-ID> and <YOUR-APP-KEY> in the following code snippet with the actual app ID and app key.   

```
    JetlinkConfig jetlinkConfig = new JetlinkConfig("<YOUR-APP-ID>", "<YOUR-APP-KEY>");
   
```


### 3. Initialize User

You can send basic user information at the beginning to give you more context on the user when your support agents are messaging back and forth with them.         
```
	JetLinkUser user = new JetLinkUser();
	user.setEmail("your.email.address@domain.com");
	user.setName("Tom");
	user.setSurname("Cruise");
	JetLinkApp.getInstance(getApplicationContext()).setUser(user);
        
```

### 4. 
 Call init() method of JetlinkApp to make network calls.
```
    JetLinkApp.getInstance(getApplicationContext()).init(jetlinkConfig);
```

### 5. Call the Chat Activity

Just call JetLinkChatActivity and it will open a ready-to-use chat screen;

```
    Intent intent = new Intent(MainActivity.this, JetLinkChatActivity.class);
    startActivity(intent);
```


![](https://public.jetlink.io/files/assets/images/toolkit/android-chat-1.jpeg)

## VIDEO TUTORIAL
Altough we have clearly explained everthing, a video tutorial may still be helpful.

[![IMAGE ALT TEXT HERE](https://github.com/jetlinkio/jetlink-android-sdk/blob/master/app/src/main/res/mipmap-hdpi/jetlink_Youtube_Video2.png)](https://www.youtube.com/watch?v=LmoE6XGCl0c)