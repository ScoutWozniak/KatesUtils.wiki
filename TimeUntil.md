TimeUntil provides a variety of functionality when it comes to counting down time.

## Timer
You can use TimeUntil as a simple timer.
### Beginning Timer

`TimeUntil timer = 3;`

### Checking Time Up
```
if (timer.TimeUp) {
    # Code here blah blah blah
}
```

## Percentage
`TimeUntil.percentage` returns a value between 0-1.  This value is the distance from start to end in the form of a float.  There are a variety of use cases, such as lerping an object from position to position overtime, or using this in conjunction with the easing functions to create more variety in timings.