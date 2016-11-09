# Jetlink Android SDK
![Jetlink](https://app.jetlink.io/Assets/custom/img/jetlink_logo.png)

## Instant customer service and commerce with messaging

### Jetlink is the easiest way to connect with your customers for selling and support

------------------------------------------------------------------------------------

# JetLink Android SDK Integration Steps
### 1. Add dependencies to our app module's Gradle file. (project/app/build.gradle)

```
dependencies {
    compile 'com.veslabs.jetlink:jetlinklibrary:1.0.0'
}
```




### 2. Initialize JetLink

Add the following to your app's launcher activity’s onCreate() method. Please ensure JetLink.init() is invoked before you use any feature of JetLink SDK. 
Don't forget to replace the <YOUR-APP-ID> and <YOUR-APP-KEY> in the following code snippet with the actual app ID and app key.   

```
    JetlinkConfig jetlinkConfig = new JetlinkConfig("<YOUR-APP-ID>", "<YOUR-APP-KEY>");
    JetLinkApp.getInstance(getApplicationContext()).init(jetlinkConfig);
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


### 4. Call the Chat Activity

Just call JetLinkChatActivity and it will open a ready-to-use chat screen;

```
    Intent intent = new Intent(MainActivity.this, JetLinkChatActivity.class);
    startActivity(intent);
```