This Noteapp support Calendar, Table, Memo and configuartion.
Among them, configuration are not done because I can't implement sound and password functions.

Calendar component are copied from 
* https://github.com/react-component/calendar


I wanted to decorate the page with css, but I couldn't because it didn't work.
There may be some other methods for using css in javasciprt for React.


>GIVE UP! I CAN'T DO! THERE ARE NO INFORMATION ABOUT CONNECTING REACT AND FLASK AT ALL!
>THIS IS TOO HARSH FOR SOPHOMORE!

(How it should have done)
1.Client sends one of the message among request for table / request for memo / save table / save memo<br/>
2.Depending on message, Server sends table/memo or it saves data on table or memo Table in sqlite3<br/>
3.if latter, server sends table/memo to client after saving the data
