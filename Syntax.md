***For help understanding a BNF spec, [read this](https://www.w3.org/Notation.html).***

String ::= TEXT | [' "] RAWTEXT [' "]

[Variable](https://github.com/Alonely0/Voila/wiki/Variables) ::= @[varname](https://github.com/Alonely0/Voila/wiki/Variables#available-variables) ; if the `varname` is invalid, it will be treated as string

[Conditional](https://github.com/Alonely0/Voila/wiki/Conditionals#conditional-structure) ::= ( Literal [BIN_OP](https://github.com/Alonely0/Voila/wiki/Conditionals#operator-list) Literal *( [BIN_PREC](https://github.com/Alonely0/Voila/wiki/Conditionals#types-of-precedence) Conditional ) ) ; a basic binary conditional

[Operation](https://github.com/Alonely0/Voila/wiki/Operations) ::= [[unsafe](https://github.com/Alonely0/Voila/wiki/Safety)] [FN](https://github.com/Alonely0/Voila/wiki/Operations#list-of-all-operations)(1#Literal) ; a regular function called with arguments inside parenthesis. Might contain an `unsafe` before itself.

[Cycle](https://github.com/Alonely0/Voila/wiki/Cycles) ::= 1*Operation

[Target](https://github.com/Alonely0/Voila/wiki/Targets) ::= Conditional { Cycle *(; Cycle ) }

[Voila_script](https://github.com/Alonely0/Voila/wiki/Examples) ::= 1*Target

Voila's syntax is composed of a binary conditional statement, followed by the operations, delimited within curly brackets. These are separated into cycles. A cycle is an iteration between all directory files, the operations in every cycle are executed if the file matches the conditional. Operations do execute in parallel, and cycles do execute consecutively. Cycles are separated with `;`, and operations' arguments are separated with `,`. Variables' prefix is `@`, and its value changes to the file that is evaluating. Everything within quotes (`'` or `"`) will be directly treated as raw and won't evaluate to any variable or other token. For a more intuitive explanation, go to the "Examples" section.

This might seem a little confusing, but just keep reading, and you'll see how everything becomes saner.