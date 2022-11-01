The wifi estimator is a *sensor*. That means it is more like a thermometer than anything else.

We're highlighting this for a moment as a reminder: this is a device that looks at the world around it and reports on what it sees. If you live in a house with a single thermostat and, therefore, a single heating zone for an entire house (like your humble documentation author), that means that the *temperature at the thermostat* has a *statistical* relationship to the temperature in the rest of the house. For example:

* The thermostat may read 68 (it's winter here in Maine), but the second floor is *always* warmer than the first floor, because heat rises. So, the temperature in one room might be 72 (with the door open), but in another, it might be 66 (because the door is closed). 
* The thermostat may read 68, but the basement will be 70, because the steam generation plant (it's an old house) and heating pipes put out ambient heat. So, it's actually kinda warm down there.

So, similarly, the wifi estimator monitors the world around it; depending on where you put it will impact what it "sees." We're emphasizing this for you because *developing a new, novel environmental sensor* is a very different activity from *writing a web app that sells PEZ dispensers*.

## Building the code

`cd` into the `imls-wifi-sensor` directory.

 If you have Go installed correctly, you might start by running the linter over the codebase, just to see that things are working.

```
make check
```

