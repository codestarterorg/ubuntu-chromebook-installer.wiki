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

This page is helpful: http://askubuntu.com/questions/397034/touchpad-disabled-and-cursor-invisible-with-touchscreen-laptop-on-13-10

I'm not sure what this means...