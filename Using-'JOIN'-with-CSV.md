The samples used in this article is supplied with the distribution, inside the `$HOME/opt/j-dump2csv-x.x.x/samples` folder.  

```sh
$ j-dump2csv <testjoin.conf
```
animals.csv
```csv
CODE,ALIAS
0001,Snake
0002,Bull
0004,Bear
0005,Mouse
0007,Rat
0011,Tiger
```
habitats.csv
```csv
BEAST_CODE,HOME
0001,Desert hole
0002,Prairies
0004,Forest
0005,House
0007,Hole
0011,Jungles
```
testjoin.conf
```yaml
dbtype: H2
uri: "jdbc:h2:mem:"
database: test
query: |-
  SELECT ALIAS,HOME FROM CSVREAD('animals.csv') t1, CSVREAD('habitats.csv') t2
  WHERE t1.CODE = t2.BEAST_CODE
  ;
output_format: CSV
```
Test output:
```
ALIAS,HOME
Snake,Desert hole
Bull,Prairies
Bear,Forest
Mouse,House
Rat,Hole
Tiger,Jungles
```