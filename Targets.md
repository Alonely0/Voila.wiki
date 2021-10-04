A target, it's just an (optional) conditional and some operations to execute inside cycles (all that will be discussed later). Basically, when you launch Voila (as you saw in [#Syntax](https://github.com/Alonely0/Voila/wiki/Syntax)) you give it conditionals and cycles, bottled into targets.

Oversimplifying [#Syntax](https://github.com/Alonely0/Voila/wiki/Syntax), you just `$ voila directory 'conditional? { cycles } ...`. A target is that optional conditional and those cycles, and you can put different targets in every launch, as denoted by the `...`

The conditionals of a target will evaluate a file and see if it matches, and if it does, it will execute the cycles, that are sets of operations.