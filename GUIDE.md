**REQUIREMENTS**
1. Installed python version >=3.8


**GUIDE HOW TO SET UP SheetOnline**
1. Move to the directory where you want to set up SheetOnline
2. Clone out git repository
`git clone https://github.com/madassG/SheetOnline`
3. Move into created directory
`cd SheetOnline`
4. Create virtual environment and activate it
`virtualenv venv
source venv/bin/activate`
5. Then install libraries from requirements.txt
`pip install -r requirements.txt`
6. Apply some migrations included in project
`python manage.py migrate`
6. Eventually you can launch the server
`python manage.py runserver`
7. Receive a link of the local server in your console

**ADMIN PANEL**
If you want receive an access to adminPanel you need to create superuser using:
`python manage.py createsuperuser`
and then follow instructions.
Now you can enter {site-adress}/admin/ and login using your login and password you chose.

**ADMIN PANEL SHEET TYPES ADDING**
You need to enter the admin panel and add a new note to Formats.
Enter format name and then format code.
We already have 02.20/2020.2-943 type in our program.
To add your own type you need to edit a script.

**URLs**
1. '/' - index main url
2. '/api/sheet' - url for access through api

**API**
You can use simple API requests to access to our service.
Just send a post request with CSRF-token to {site-adress}/api/sheet.
Form fields:
sheet_format: id of sheet format;
columns: comma separaten columns;
file: sheet file;
You will receive a response:
`{`
    `"status": "{status-code}",`
    `"error": {error},`
    `"result": {array-of-results}`
`}`
Where {status-code} can be 'error' or 'success',
{error} contains a error definition
{array-of-results} contains all the results in json format, for example
`...`
`{`
    `"FIO": "Ivanov Ivan Ivanovich",`
    `"mark": "10"`
`},`
`...`
