With just a few parameters ou can completely change look and feel of JetLink Chat Activity.


```
        JetLinkUIProperties uiProperties = new JetLinkUIProperties();
        uiProperties.setBackgroundColor(Color.WHITE);
        uiProperties.setIncomingMessageBackgroundColor(Color.WHITE);
        uiProperties.setIncomingMessageTextColor(Color.WHITE);
        uiProperties.setOutgoingMessageBackgroundColor(Color.WHITE);
        uiProperties.setOutgoingMessageTextColor(Color.WHITE);
        uiProperties.setBackgroundImage(Color.WHITE);
        uiProperties.setCompanyBrandLogo(Color.WHITE);
        uiProperties.setToolbarColor(Color.WHITE);

        jetlinkConfig.setJetLinkUIProperties(uiProperties);
        JetLinkApp.getInstance(getApplicationContext()).init(jetlinkConfig);
```