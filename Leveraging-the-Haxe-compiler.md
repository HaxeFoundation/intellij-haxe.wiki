Here is a list of features from the Haxe compiler which could be useful for the IDE.

##Completion
The Haxe compiler can provide completion for method and member access, method call arguments and packages.
[There is a good doc on the Haxe website](http://haxe.org/manual/cr-completion.html)
```
haxe --display Main.hx@10 -main Main
```

##Compile Errors
The Haxe compiler can output multiple compilation error with file path and line numbers, this could be used as the source for Intellij line annotations.

##XML doc generation
The Haxe compiler can generate xml doc describing all the program types and public (maybe private ?) fields.
```
haxe -xml out.xml -main Main
```

##AST Dump
The Haxe compiler can generate a dump of the AST of the whole program. Each Haxe modules is output to a different file, the file are ordered following the Haxe packages. The AST doesn't include the corresponding line and file paths.
```
haxe --no-output -D dump -main Main
```

##AST at compile-time
Using a macro with can access the AST just before code-generation. We could use that to generate custom AST dump.

