### Use a debugger

You can use [ocamldebug](http://caml.inria.fr/pub/docs/manual-ocaml/debugger.html) when recompiling with `(modes byte)` uncommented (from [src/dune](https://github.com/HaxeFoundation/haxe/blob/development/src/dune)).

### Printing

The module `TPrinting.Printer` provides many stringification functions.

Use `print_endline` to print to the console:
```ocaml
print_endline ("Some preffix " ^ TPrinting.Printer.s_type some_type);
```
Use `print_list_br` to print a list:
```ocaml
print_list_br "Some preffix: " TPrinting.Printer.s_type some_type ~cache:true;
```