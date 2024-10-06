# State
```
state <name> {
    <attribute> <=> <number>
}
```
let's figure out what this means:
- `state` - a keyword like `class` (but without methods or variables)
- `<name>` - a name of the state
- `<attribute>` - a name of attribute, can be `reload`, `recoil`, etc, see example
- `<=>` - operator, can be `=`, `+=`, `-=`, `*=`, `/=`
- `<number>` - a number, can be integer (-3, 0, 1, 3) or float (0.5, -0.5, 0.001)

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