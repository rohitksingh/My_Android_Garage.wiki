I personally believe that if you want to learn basic of Android application development 
[Android Developper](https://developer.android.com/index.html) is the best place to start.
According to official documents, An android app has 4 main components.
1)Activity
2)Service
3)Broadcast Receiver
4)Content Resolver

These are the four brothers
Chu, Boo, Hoo, Foo
And they all have got different behaviors.

Activity is more in show business,
Services are long runners but in dark (most of the time),
BroadcastReceiver is kind of watchman guy,
And the Content Providers are well.. they are more into providing stuff.

These brothers don’t directly call each other. 
They know a guy(Intent ) who knows a guy(Android OS) for this stuff.

Activating components.

So these components(Not all four actually) are activated by Intent objects.

## Meeting With Intent
Chu Boo Hoo Foo meet Intent
They invited intent one day and sat all together and ask him 
To do the communication part for them
Intent said that he will do the job if they change their names
Everyone was like OK not a big deal.
So Chu becomes chuck
Boo becomes buck
Hoo becomes Hulk
And foo becomes… well he decided to stay unactivated.

So Activity, Services ,BroadcastReceiver can be activated
By Intent objects.
