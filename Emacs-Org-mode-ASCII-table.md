[Org-mode](http://orgmode.org/) uses a plus (`+`) as an intersection character instead of requiring pipes (`|`) when drawing the header dashes of a table. The Emacs Org-mode table automatically manages ASCII tables, but requires the use of pluses for line intersections.

Here's an example of a table in [Org-table](http://orgmode.org/worg/org-tutorials/tables.html) [syntax](http://orgmode.org/manual/Built_002din-table-editor.html#Built_002din-table-editor). The only difference from the [PHP Markdown](https://michelf.ca/projects/php-markdown/) table syntax is the use of `+` instead of `|` in the header dash line.

    | Column A | Column B | Column C |
    |----------+----------+----------|
    | Cell A1  | Cell B1  | Cell C1  |
    | Cell A2  | Cell B2  | Cell C2  |
    | Cell A3  | Cell B3  | Cell C3  |

It is rendered as:

| Column A | Column B | Column C |
|----------|----------|----------|
| Cell A1  | Cell B1  | Cell C1  |
| Cell A2  | Cell B2  | Cell C2  |
| Cell A3  | Cell B3  | Cell C3  |

This alternate syntax was added by [Pull Request #194](https://github.com/vmg/redcarpet/pull/194).