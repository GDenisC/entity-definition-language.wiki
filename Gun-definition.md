# gun
Read state definition if you didnt yet.
```
gun <name> {
    <property> <=> <number>
}
```
- <property> - name of a property, can be `length`, `width`, `x`, `y`, `type`, `stats`, `angle`, `aspect`
- <number> - number, but you can use `d` - diameter of the tank (only `length` and `width`)

# Examples
```
gun basic {
    length = 0.9d
    width = 0.4d

    type = Bullet
    stats = basic
}
```
```
gun twin extends basic {
    length = 1d

    stats += twin
}
```