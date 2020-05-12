Written in React <br />
To change hostname for web pages from default https://wf.csteer.pro to http://localhost, for example, change 

`echo "REACT_APP_HOSTNAME=https://wf.csteer.pro" > $PROJECT_DIR/web/.env`

in deploy.sh, or, if you already run this script, change the first line in /web/.env. <br />
Don't forget to re-build pages after that. <br />
Also, don't use https:// with localhost. <br />

## GET page
Get page fetches all data in db with get request and displays it. You can view all database elements from it. Also you can view them individually and change or delete them on their individual pages. <br />

## POST page
Post page offers you to create a new database item through interactive UI. Supports attachments. <br />

Authors and maintainers: [Andrey](https://github.com/HacksDev) and [Kirill](https://github.com/kirillr123) 