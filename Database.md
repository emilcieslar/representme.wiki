The database is now in SQLite cause I couldn't get MySQL to work at uni. 

I think it will be easier to port it to MySQL, for deployment, from SQLite than Postgres. If something worked in Postgres, it might fail in MySQL. If something worked in SQLite, it might just as well work on MySQL. 

Stuff to worry about: 

1. You cannot get_or_create!
1. Atomicity is not enforced, I'll tell it to enforce it, but tbh, it will be just a strong suggestion!
1. What does that mean to you? Sometimes... you cannot do read and writes and read and writes and expect it to work well or even work. If you are wondering when you are writing to the database, that is whenever a user rates or comments on a law.

Finally, the populating script has problems (not bugs, just problems). When you run it if it doesn't magically work, please check this [page with guidance](https://github.com/emilcieslar/tangowithdjango/wiki/How-to-populate-data-from-Populate_from-scraper.py)
