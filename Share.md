https://gist.github.com/intraduct/f737f23af3136ef015294a3ade228c8e


Auto auto increment Id nach Insert:
```SQL
INSERT INTO users (username,password) VALUES ('aa','aaa');
SELECT id FROM users WHERE id = @@Identity;
```