The range safety is a module added by RP0 to all quick destruction of a rocket that has taken a wrong turn.

Disabling it
```
@PART[*]:HAS[@MODULE[ModuleRangeSafety]]:FOR[zzzRP-0]
{
    !MODULE[ModuleRangeSafety],*{}
}
```

