To see your touch pad settings, run this command:
```
synclient -l | grep Touch
```

You should see something like this:

```
    TouchpadOff             = 2
```

Instead, I saw this:
```
Couldn't find synaptics properties. No synaptics driver loaded?
```

I'm not sure what this means...