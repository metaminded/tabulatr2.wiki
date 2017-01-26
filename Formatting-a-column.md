If you want to add a minor twist to value of a column, you may utilize a *format* option instead of adding a block. *Format* takes either a symbol to be used in a view context, a string for hash formatting, or a Proc.

For example, if you want to [format your dates and times according to global defaults](http://stackoverflow.com/a/17870763/673826), you may use `:format => :l`.