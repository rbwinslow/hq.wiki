# XPath Compliance

`hq` started out as an implementation of [XPath 1.0](https://www.w3.org/TR/xpath/) for HTML. Unlike XPath, however, HQuery provides no support for namespaces, since they don't exist *as such* in HTML. So element name tests, for example, never have a [prefix](https://www.w3.org/TR/REC-xml-names/#NT-PrefixedName).

While HQuery does support the ``comment()`` node test (as well as ``node()`` and ``text()``), it doesn't support ``processing-instruction()`` *because HTML*.

## Deviations

HQuery introduces some deviations from standard XPath behavior in the interest of simplifying the more common use cases in `hq`'s wheelhouse, namely scraping data from HTML and producing programmatic output.

### [string-value](https://www.w3.org/TR/xpath/#dt-string-value)

When 'hq' derives a string-value from HTML element or attribute content, it automatically normalizes space in the string (by running the text through the `normalize-space()` function) and it converts non-breaking space characters to regular spaces. This is all done so that you don't have to pack your expressions with wordy `normalize-space()` and `translate()` calls.

# HTML Parsing

`hq` uses [Beautiful Soup](https://www.crummy.com/software/BeautifulSoup/bs4/doc/) version 4, configured with the Python html.parser, to parse its HTML input.

# XQuery Features

HQuery borrows basic automation constructs from XQuery like iteration and branching, but it leaves behind all of the complex XML Schema integration features that don't apply to HTML. Since `hq` is designed to be used in the form of expressions on the command line, HQuery doesn't allow you to define your own functions as XQuery does.

HQuery also borrows the notion of sequences from XQuery, including ranges and the use of commas to construct a sequence explicitly.

## Iteration (FLWOR)

`hq` implements just the `for`, `let` and `return` clauses of the standard XQuery [FLWOR](https://www.w3.org/TR/xquery/#id-flwor-expressions) expression. All FLWOR expressions have to conclude with a `return` expression, and `let` clauses can appear before the `for` clause (where variables will apply globally across all iterations) or after the `for` clause (where they will be local to a given iteration):

    let $pi := 3.14159
    for $el in //circle
    let $C := 2 * $pi * number($el/@r)
    return `Circle at (${$el/@cx}, ${$el/@cy}) circumference is $C`

The `for` clause is optional; you might use a FLWOR just because you want to declare a variable:

    let $r := //rect[@id="foo"] return $r/@width * $r/@height

### Quick Iteration, a.k.a., Abbreviated FLWOR

HQuery offers a shorthand for all of this semi-wordy `for` and `return` business, when you just need to iterate and don't need to declare any variables. It's called an abbreviated FLWOR:

    //circle -> `Circle at (${$_/@cx}, ${$_/@cy}) circumference is ${$_/@r * 6.2832}`

The expression to the left of the arrow plays the same role as the expression that follows the keyword `in` in a regular FLWOR `for` clause, and the expression to the right is the `return` expression. In that expression, the variable `$_` is implicitly defined to contain the sequence item at the current step in the iteration.

## Conditional branching (`if`/`then`/`else`)

You can use XQuery's conditional expression syntax directly:

    if (//input[@type="number"]) then "Has number fields" else "No number fields"

## Ranges and Sequences

You can use the `to` keyword to produce a range of numbers, and the comma (",") operator to assemble sequences:

    ~$ echo '<html/>' | hq '(1 to 3) -> `And-a-$_!`'
    And-a-1!
    And-a-2!
    And-a-3!

    ~$ echo '<html/>' | hq '1, "two", 3.3, true()'
    1
    two
    3.3
    true

# Interpolated Strings

`hq` supports interpolated or "template" string literals, just like [JavaScript 6](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals), [Ruby](https://en.wikibooks.org/wiki/Ruby_Programming/Syntax/Literals#Interpolation) and [other](http://perl101.org/strings.html) [languages](http://docs.groovy-lang.org/latest/html/documentation/index.html#_string_interpolation). Interpolated strings are surrounded by back-ticks, unlike regular string literals (which are surrounded by either single or double quotation marks).

Inside an interpolated string, a bare variable reference (a dollar sign followed by a name) will be replaced with the [string value](https://www.w3.org/TR/xpath/#dt-string-value) of the variable:

    let $foo := "world" return `Hello, $foo!`

If you need to evaluate a more complicated expression, put it inside curly braces following a dollar sign:

    let $pi := 3.14159 return `The unit circle's circumference is ${2 * $pi}`

## Filters

Complex embedded expressions in HQuery interpolated strings (the ones with curly braces, like `${2 * $pi}`), can include one or more "filters" to transform the evaluated value of the expression before injecting it into the string. These filters appear immediately after the open curly brace character, and take the form of a very short abbreviation followed by a sequence of filter arguments delimited by colons.

This first example illustrates the "join" filter, which concatenates the string values of all of the items in a sequence with an optional delimiter in between items. The "join" filter's abbreviation is `j`, and it accepts the delimiter as its single, optional argument:

    `${j:, ://ul[@id="edit-menu"]/li}`
       -----
         |
      Here's the filter part, in case you missed it.

Given the following HTML:

    <html>
    <body>
      <ul id="edit-menu">
         <li>Add</li>
         <li>Edit</li>
         <li>Delete</li>
      </ul>
    </body>
    </html>

The HQuery expression would produce:

    Add, Edit, Delete

If we decide not to provide any delimiter value, we still have to put the same number of colons:

    ~$ cat document.html | hq '`${j:://ul[@id="edit-menu"]/li}`'
    AddEditDelete
