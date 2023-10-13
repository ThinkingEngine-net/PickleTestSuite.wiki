# Regular Expressions 
Some Pickle statements support regular expressions to extract data or assert that data is correct.

# What is a regular expression? 

A regular expression, regex or regexp[1] (sometimes called a rational expression)[2][3] is a sequence of characters that define a search pattern. Usually, such patterns are used by string searching algorithms for "find" or "find and replace" operations on strings, or for input validation. It is a technique developed in theoretical computer science and formal language theory.

The concept arose in the 1950s when the American mathematician Stephen Cole Kleene formalized the description of a regular language. The concept came into common use with Unix text-processing utilities. Different syntaxes for writing regular expressions have existed since the 1980s, one being the POSIX standard and another, widely used, being the Perl syntax.

Regular expressions are used in search engines, search and replace dialogues of word processors and text editors, text processing utilities such as sed and AWK, and lexical analysis. Many programming languages provide regex capabilities either built-in or via libraries.

See [Wikipedia](https://en.wikipedia.org/wiki/Regular_expression)

# Learning  to use regular expressions

There are many resources on the web that will help with using regular expressions. Here is a good introduction:

[Regular Expressions Tutorial #1 - What is RegEx?](https://www.youtube.com/watch?v=r6I-Ahc0HB4)

There is also an excellent guide to all things RegExp [here](https://www.regular-expressions.info/quickstart.html).

# Testing Regular Expressions

There are many [desktop and online tools](https://www.hongkiat.com/blog/regular-expression-tools-resources/) that can test/verify your regular expressions.  

Pickle recommend using [MyRegexTester.com](https://www.myregextester.com).

# Using Regular Expressions

The following examples would all work, and the steps would pass:

``` Gherkin
Then I extract "(cat|dog|pet)" from "I have a cat in the house." and record it to {MyPet}
Then I extract "(cat|dog|pet)" from "I have a dog in the house." and record it to {MyPet}
Then I extract "(cat|dog|pet)" from "I have a pet in the house." and record it to {MyPet}
```

The regular expression ```(cat|dog|pet)``` searches the text for any of three keywords (cat, dog or pet). It would store the keyword in the variable ```MyPet```.

Explanation from  [[https://www.myregextester.com|MyRegexTester.com]]

```
NODE                     EXPLANATION
----------------------------------------------------------------------
(?-imsx:                 group, but do not capture (case-sensitive)
                         (with ^ and $ matching normally) (with . not
                         matching \n) (matching whitespace and #
                         normally):
----------------------------------------------------------------------
  (                        group and capture to \1:
----------------------------------------------------------------------
    cat                      'cat'
----------------------------------------------------------------------
   |                        OR
----------------------------------------------------------------------
    dog                      'dog'
----------------------------------------------------------------------
   |                        OR
----------------------------------------------------------------------
    pet                      'pet'
----------------------------------------------------------------------
  )                        end of \1
----------------------------------------------------------------------
)                        end of grouping
----------------------------------------------------------------------
```

If we used the statement:

``` Gherkin
Then I extract "(cat|dog|pet)" from "I have a bird in the house." and record it to {MyPet}
```

It would fail because the words cat, dog and pet cannot be found.

# How does it Match

It will match using one or more [capture groups](https://www.regular-expressions.info/brackets.html). The rules are applied as follows:

* If no capture groups are defined - There is no match.
* If there is one capture group - The data is matched against the grouped data.
* If there is more than one capture group - the data is matched against all groups, and the data across all groups is returned.

# Warning

It is as intelligent as the regular expression you create.  For example if you had the statement:

``` Gherkin
Then I extract "(cat|dog|pet)" from "I have a bird in the cat." and record it to {MyPet}
```

It would work and record ```cat``` because it appears in the sentence.

We could refine the regular expression to validate the whole sentence:

``` Gherkin
Then I extract "I\shave\sa\s(cat|dog|pet)\sin\sthe\shouse" from "I have a bird in the cat." and record it to {MyPet}
```

**Note:** ```\s``` tells the regular expression you are looking for a "whitespace" (space). 

It would now fail because the sentence does not match.

Explanation:

```
NODE                     EXPLANATION
----------------------------------------------------------------------
(?-imsx:                 group, but do not capture (case-sensitive)
                         (with ^ and $ matching normally) (with . not
                         matching \n) (matching whitespace and #
                         normally):
----------------------------------------------------------------------
  I                        'I'
----------------------------------------------------------------------
  \s                       whitespace (\n, \r, \t, \f, and " ")
----------------------------------------------------------------------
  have                     'have'
----------------------------------------------------------------------
  \s                       whitespace (\n, \r, \t, \f, and " ")
----------------------------------------------------------------------
  a                        'a'
----------------------------------------------------------------------
  \s                       whitespace (\n, \r, \t, \f, and " ")
----------------------------------------------------------------------
  (                        group and capture to \1:
----------------------------------------------------------------------
    cat                      'cat'
----------------------------------------------------------------------
   |                        OR
----------------------------------------------------------------------
    dog                      'dog'
----------------------------------------------------------------------
   |                        OR
----------------------------------------------------------------------
    pet                      'pet'
----------------------------------------------------------------------
  )                        end of \1
----------------------------------------------------------------------
  \s                       whitespace (\n, \r, \t, \f, and " ")
----------------------------------------------------------------------
  in                       'in'
----------------------------------------------------------------------
  \s                       whitespace (\n, \r, \t, \f, and " ")
----------------------------------------------------------------------
  the                      'the'
----------------------------------------------------------------------
  \s                       whitespace (\n, \r, \t, \f, and " ")
----------------------------------------------------------------------
  house                    'house'
----------------------------------------------------------------------
)                        end of grouping
----------------------------------------------------------------------

```





