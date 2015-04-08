### Master TODO

An effort to capture what else needs to be implemented. 


Work pending to do can be broadly divided into,
 
1. Features that need to be implemented

2. Bugs that need to be fixed 



##### Features

Here's that list of high level feature areas. These are not in any order of priority.

1. [ ] Use Haxe compiler for, 
	* [ ] AST generation
	* [ ] syntax parsing
	* [ ] error checking / marking
	* [ ] code completion / code-assist 
2. [ ] Effective code generation for
	* [ ] new Haxe class, enum, interface, package
	* [ ] a new implementation class for an interface
	* [ ] missing methods of interface(s), in an implementation class  (listing in pop-up, for selecting what to generate) 
	* [ ] desired overrides of base classes, in a derived class  (listing in pop-up, for selecting what to generate) 
3. [ ] For JS/HTML5 target: ability to build modules/project but continue to use browser's (Firefox/Chrome) built-in debugger.
4. [ ] MUnit code generation and runtime support for these targets: C++, Java, Flash
	* [ ] unit test code generation for a file, package
	* [ ] automatic running of unit tests and displaying result summary, detail
5. [ ] Fixing 'find usages' to be correct/complete (without type inference complexity expectation which is not possible in any IDE)
6. [ ] Code refactoring features completeness, some of these are already functional:
	* [ ] rename
	* [ ] move
	* [ ] pull up, push down 
7. [ ] Completeness in support for code information tool-tips when
	* [ ] accessing classes, methods, member variables, properties
	* [ ] accessing current argument in a method 
	* [ ] hovering over a method, class 
	* [ ] if possible, showing base doc instead of @inheritDoc
8. [ ] Try to achieve feature parity with IntelliJ's feature richness in code completion for Java language - see http://jetbrains.dzone.com/articles/top-20-code-completions-in-intellij-idea
9. [ ] When Haxe to Java/Flash compilers emit native debugging information - enhance this plug-in so that it integrates those compiler updates, making it possible for debugging the Haxe code for those targets (Java/Flash) similar in experience to debugging Haxe code for C++ target



##### Bugs
    - These are tracked at https://github.com/TiVo/intellij-haxe/issues
    - [ ] One of the essentials is to achieve robustness in v14 compatibility... at least same level as v13.1.6 ... this will allow enterprise developers to switch over to v14 and going forward we can just focus on developing/targetting v14.



