

- https://kimsereylam.com/sqlite/2020/03/06/full-text-search-with-sqlite.html


```
SELECT MAX(rowid) from comment_letter cl 
```

```
use db.sqlite


.show databaase

show tables;

CREATE TABLE company(
com_id text(4),
com_name text(15)
);



INSERT INTO artists (name)
VALUES
	("Buddy Rich"),
	("Candido"),
	("Charlie Byrd");
	

SELECT
	ArtistId,
	Name
FROM
	artists
ORDER BY
	ArtistId DESC;
```