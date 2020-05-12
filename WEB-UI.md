Written in React <br />
To change hostname for web pages from default https://wf.csteer.pro, for example, to http://localhost, change 

`echo "REACT_APP_HOSTNAME=https://wf.csteer.pro" > $PROJECT_DIR/web/.env`

in deploy.sh, or, if you already run this script, change the first line in /web/.env.
Don't forget to re-build pages after that. Also, don't use https:// with localhost.

## GET page
Get page fetches all data in db with get request and displays it. <br />

## POST page
Post page offers you to create a new database item through interactive UI. Supports attachments. <br />

## PUT page
Put page is used for modifying data in database. <br />

## DELETE page
Deletes database items based on entered filters.<br />

Authors and maintainers: [Andrey](https://github.com/HacksDev) and [Kirill](https://github.com/kirillr123) 