1. connect via
   ```
   docker exec -it mysql bash
   ```
1. access the db
   ```
   mysql -uroot -pdebezium inventory
   ```
1. run update queries; for example
   ```sql
   update users set firstname='mario' where username='mariorossi';
   ```