When Jetlink library's connection status is changed, it sends a broadcast. We mean when your app connects to Jetlink Server or disconnects from.

In such a case you may want to disable your chat button or give a message to user or do something else. All you need to do is to register a broadcast for Jetlink authentication broadcasts.


```    
    public static final String KEY_XMPP_AUTHENTICATED = "KEY_XMPP_AUTHENTICATED";

    private class JetLinkBroadcastReceiver extends BroadcastReceiver {
        @Override
        public void onReceive(Context context, Intent intent) {
            Log.d(TAG, "onReceive() called with: context = [" + context + "], intent = [" + intent + "]");
            boolean authenticated = intent.getParcelableExtra(KEY_XMPP_AUTHENTICATED);
       
           if(authenticated){
                Log.d("You're authenticated to Jetlink server.");
            }else{
                Log.d("You're disconnected from Jetlink server.");
            }
        }
    }

```

In one of your activities, just register this Broadcast.

```
     JetLinkBroadcastReceiver jetLinkAuthenticationReceiver = new JetLinkBroadcastReceiver();
     LocalBroadcastManager.getInstance(getApplicationContext()).registerReceiver(jetLinkAuthenticationReceiver, new IntentFilter(KEY_JETLINK_AUTHENTICATION_BROADCAST));

```

That'a all!.  From now, ayntime connection status is changed, you will be notified via boradcasts.

Have Fun!