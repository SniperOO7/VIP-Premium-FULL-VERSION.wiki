# Frequently asked questions
### Why is plugin not working ?
* Wrong database connection or not working database
    * In error log search for this error: `[SM] Exception reported: Invalid database Handle 0 (error: 4)`
    * You can be 100% sure that you have something wrong with your database or you with your connection to your database
    * Solution:
        1. Check database.cfg if you have right connection
        2. Check your MySQL database, because maybe is problem with whole database 