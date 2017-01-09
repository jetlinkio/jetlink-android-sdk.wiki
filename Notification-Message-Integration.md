You need to integrate Firebase Cloud Messaging (FCM) into your app in order to get messages while your app is killed. Because this mechanism uses push messages to trigger Jetlink and Jetlink works with Firebase Cloud Messaging System of Google.

If you haven’t already integrated FCM, do so by following the instructions [here](https://firebase.google.com/docs/cloud-messaging/android/client). 
After following FCM steps for integration, follow these 2 steps to connect Hotline and FCM.

## Step 1: Send Registration Token
In the app’s implementation of  FirebaseInstanceIdService, send the token to Jetlink as follows

```

@Override
public void onTokenRefresh() {
    String token = FirebaseInstanceId.getInstance().getToken();
    JetlinkApp.getInstance(getApplicationContext()).updateFcmRegistrationToken(token);
}

```
