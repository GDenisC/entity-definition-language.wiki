# State
```
state <name> {
    <attribute> <=> <number>
}
```

# Examples
```
state basic {
    reload = 10.5
    recoil = 1.4
    shudder = 0.1
    damage = 0.75
    speed = 4.5
    spray = 15
}
```
```
state twin {
    recoil *= 0.5
    shudder *= 0.9
    health *= 0.9
    damage *= 0.7
    spray *= 1.2
}
```