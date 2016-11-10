JetLink also provides a FAQ (Frequently Asked Questions) section which is required most of the times.

You should  define questions and answers using JetLink Admin Console and then call FAQActivit in your mobile app.



````

   JetlinkConfig jetlinkConfig = new JetlinkConfig("<YOUR-APP-ID>", "<YOUR-APP-KEY>");
   JetLinkApp.getInstance(getApplicationContext()).init(jetlinkConfig);


   Intent intent = new Intent(MainActivity.this, FaqActivity.class);
   startActivity(intent);

```

After that, FAQ screen will appear and list all the questions and answers which are defined by you from JetLink Admin Console.

![](https://public.jetlink.io/files/assets/images/toolkit/android-faq1-1.jpeg)

![](https://public.jetlink.io/files/assets/images/toolkit/android-faq2-1.jpeg)