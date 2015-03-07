1. You need to install dateutil (with whatever works on your system, pip, easy-install... even get the package from some site and install it, I don't care)
1. If you are not on windows, tough luck at the moment, I have all paths set up with \\. If you are on windows after emil pushes, tough luck, cause he has all paths set up with /. I'll change the paths to sth that works for everyone some time in the future (Emil: I didn't do the push for the original file so don't worry, it stayed the same)
1. If it does not work and you have followed the workflow in the tutorial (which is not perfect, don't always trust the tutorial), send Cristina a print screen of your error.

Suggestions for fixes:
- if you get weird import errors such as not finding settings, make sure your root folder is the second tangowithdjango. Not the big big one, the second one. You do that by setting it as your root in your IDE (or not, I don't care, just find a way to make it your root). I think you most likely need to tell django that this is now your root (you did just tell python). So run:  python manage.py shell . If you don't like/trust IDEs (which is understandable) make sure you are in the root folder when you run that.
- If you get 'no module named representME' please tell me!! But a temporary fix might be just changing in tangotihdjango/settings, at INSTALLED APPS, from representME to tangowithdjango.representME . Now go back to the populating script and if it doesn't run, change the line that set the DJANGO_SETTINGS_MODULE to set it to just settings (cause your root is already set up ok). After you got your db populated, when you go back to running manage.py runserver or whatever else, change the settings script back.





Cristina
***

**DO NOT MOVE STUFF AROUND!** if you really need data in your db and Cristina hasn't provided help do the following...

***


Populate_from scraper.py doesn't work properly until you make some changes.

1. You have to move the script from Populate folder to your base directory (where manage.py file is)
2. You have to move data.py script the same way as well
3. Using pip, you have to install dateutil package to your virtual environment
4. You have to change paths in Populate_from scraper.py from having "\" or "\\" to having only "/"
5. There is one change in data.py with path as well on line 37 (/tangowithdjango/scraper/report_scraper/new_data/)

After that it should populate the data to your database just fine.