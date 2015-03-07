Populate_from scraper.py doesn't work properly until you make some changes.

1. You have to move the script from Populate folder to your base directory (where manage.py file is)
2. You have to move data.py script the same way as well
3. Using pip, you have to install dateutil package to your virtual environment
4. You have to change paths in Populate_from scraper.py from having "\" or "\\" to having only "/"
5. There is one change in data.py with path as well on line 37 (/tangowithdjango/scraper/report_scraper/new_data/)

After that it should populate the data to your database just fine.