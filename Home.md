This Noteapp support Calendar, Table, Memo and configuartion.<br/>
Among them, configuration are not done because I can't implement sound and password functions.<br/>

> ### hello_world/src/components/Content: React code
> ### 4_10/app.py : Flask code + sqlite database
> Other files are remains of practicing

Calendar component are copied from <br/>
* https://github.com/react-component/calendar<br/>


I wanted to decorate the page with css, but I couldn't because it didn't work.<br/>
There may be some other methods for using css in javasciprt for React.<br/>


>I give up. There are no information about how to fix errors including 404 not found.<br/>

(How it should have done)<br/>
1.Client sends one of the message among request for table / request for memo / save table / save memo<br/>
2.Depending on message, Server sends table/memo or it saves data on table or memo Table in sqlite3<br/>
3.if latter, server sends table/memo to client after saving the data
