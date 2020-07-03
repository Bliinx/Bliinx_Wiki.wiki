## Why is important lint?

* Improve readability
* Avoid developers use different styles
* We can use it as a step to validate code quality itself
* It Lets to reviewers put the focus on the behavior of the code

## Pre-commint dev-dependency

Pre-commit allows to validate your code lint rules, or what you need, on each git commit using a githook package for npm.

Lint rules promote and enforce consistency as well as avoiding common pitfalls.

### Skip pre-commit

If you need to bypass the checks for whatever reason then you can pass the -n option to the commit message.

`git commit -m “do not validate me” -n`