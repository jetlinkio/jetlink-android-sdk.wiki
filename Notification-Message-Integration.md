You need to integrate Firebase Cloud Messaging (FCM) into your app in order to get messages while your app is killed. Because this mechanism uses push messages to trigger Jetlink and Jetlink works with **Firebase Cloud Messaging** System of Google.

If you haven’t already integrated FCM, do so by following the instructions [here](https://firebase.google.com/docs/cloud-messaging/android/client). 
After following FCM steps for integration, follow these 3 steps to connect Jetlink and FCM.

## Step 1: Enter your FCM Server Key To Jetlink Admin Console
We assume you have created a Firebase app for your Android app (as we mentioned above). Now, on Firebase console go to **Settings -> Cloud Messaging**. You will see **Server Key** which is a very long string.

Copy Server key from **Firebase console** . Go to **admin console of Jetlink** ([app.jetlink.io](app.jetlink.io)). Login with your credentials. 

On the left menu, click on **Mobile SDK** , then select **Android** tab. Then paste you server key to regarding textbox and click on **SAVE** button.
 
![Jetlink FCM Integration](https://github.com/jetlinkio/jetlink-android-sdk/blob/master/app/src/main/res/mipmap-hdpi/serverkey.png)

## Step 2: Send Registration Token
For this step, you have to write a **Service** that implements **FirebaseInstanceIdService.java** class of Firebase.
In the app’s implementation of  **FirebaseInstanceIdService**, send the token to Jetlink as follows

```

public class MyFirebaseInstanceIDService extends FirebaseInstanceIdService {
   
           @Override
           public void onTokenRefresh() {
               String token = FirebaseInstanceId.getInstance().getToken();
               JetlinkApp.getInstance(getApplicationContext()).updateFcmRegistrationToken(token);
           }

}

```

Hence, your server key will be stored to the Jetlink's cloud messaging database.

## Step 3: Handle FCM Message
For this step, you have to write a **Service** that implements **FirebaseMessagingService.java** class of Firebase.
In the app’s implementation of  **FirebaseMessagingService**, pass the RemoteMessage object to Jetlink if it is a Jetlink notification. 

```
public class MyFirebaseMessagingService extends FirebaseMessagingService {
  
    @Override
    public void onMessageReceived(RemoteMessage remoteMessage) {
        Log.e(TAG, "From: " + remoteMessage.getFrom());

        if (remoteMessage == null)
            return;


        if(JetlinkApp.isJetlinkNotification(remoteMessage)){
            Log.d(TAG, "Data Payload: " + remoteMessage.getData().toString());
            JetlinkApp.getInstance(getApplicationContext()).handleFcmNotificationMessage(remoteMessage);
        }else{
            //this's not a Jetlink message. Do whatever you want.
        }
    }

}
```

## RESULT

|<img src="https://github.com/jetlinkio/jetlink-android-sdk/blob/master/app/src/main/res/mipmap-hdpi/device-2017-01-13-165639.png" width="300">|<img src="https://github.com/jetlinkio/jetlink-android-sdk/blob/master/app/src/main/res/mipmap-hdpi/device-2017-01-13-165819.png" width="300">|





## VIDEO TUTORIAL
Altough we have clearly explained everthing, a video tutorial may still be helpful.

[![IMAGE ALT TEXT HERE](https://github.com/jetlinkio/jetlink-android-sdk/blob/master/app/src/main/res/mipmap-hdpi/jetlink_Youtube_Video.png)](https://www.youtube.com/watch?v=-m2MoRdYfgM)