
# Some quick notes before we show you the schemas.

* anything prefixed with $ needs some form of parsing, `children`
will be assumed as a normal child object while `$children`
is assumed to be some dynamic child list, NOTE: Currently `$` properties
will override any normal variants maybe in the future we should support both.