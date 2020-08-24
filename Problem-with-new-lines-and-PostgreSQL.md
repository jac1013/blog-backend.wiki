When writing new lines in PostgreSQL we have to consider 2 things:

* We have to escape the string when inserting or updating like this: https://stackoverflow.com/questions/935/string-literals-and-escape-characters-in-postgresql#938. To use this we have to use SQL query to be able to use the E' syntax
* We have to use `\r\n` because `\n` alone wasn't working, at least this is the case for us using the latest PostgreSQL version.

Later on, if we are going to write the content of the blog in an editor we have to consider this. For now we only have to consider it when writing the blog post in adminer.