# CHANGES TO DOCUMENTATION

1. PUT /books/rating/:isbn instead of delete
2. in DELETE and GET /books/:author, it should be changed to DELETE /books/author/:name
3. Elaborate on /books/author/:name to properly define syntax on author. IE, not case-sensitive, first-name then last-name, etc.
4. change DELETE /books/title/:name to only delete books that match an EXACT string
5. POST /books needs to be changed slightly
6. POST /books/:isbn/:rating should be a number and not a float
7. Change GET /books/ to include pagination