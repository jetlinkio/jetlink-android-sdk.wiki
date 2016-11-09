JetLink SDK is flexible and highly customizable. With just a few parameters you can completely change look and feel of JetLink Chat Activity.


```
        JetLinkUIProperties uiProperties = new JetLinkUIProperties();
        uiProperties.setBackgroundColor(Color.WHITE);
        uiProperties.setIncomingMessageBackgroundColor(Color.RED);
        uiProperties.setIncomingMessageTextColor(Color.WHITE);
        uiProperties.setOutgoingMessageBackgroundColor(Color.GREEN);
        uiProperties.setOutgoingMessageTextColor(Color.RED);
        uiProperties.setBackgroundImage(R.drawable.bg);
        uiProperties.setCompanyBrandLogo(R.drawable.brand);
        uiProperties.setToolbarColor(Color.BLUE);

        jetlinkConfig.setJetLinkUIProperties(uiProperties);
        JetLinkApp.getInstance(getApplicationContext()).init(jetlinkConfig);
```


What you can customise:
* Brand Logo on the top
* Toolbar's color
* Background color of whole chat screen 
* Background color of incoming messages
* Text color of incoming messages
* Background color of outgoing message
* Text color of outgoing message

### Don't forget, you have to give uiProperties to the JetLink before you call JetLinkChatActivity.