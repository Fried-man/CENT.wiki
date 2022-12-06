We have the following tables set up at as of v0.5.0

<img width="231" alt="Screen Shot 2022-12-05 at 10 12 08 PM" src="https://user-images.githubusercontent.com/29467345/205803578-74027a92-2745-42d1-b71e-f431d77a9430.png">

There is a pattern with the table naming convention:

Given a virus name {name}, create 2 tables:
<br>
{name}_accessions and {name}_genomes
<br>
<br>
{name}_accessions has the following information:
<br>

```
accession VARCHAR(50) PRIMARY KEY UNIQUE,
completeness VARCHAR(10) NOT NULL,
nucleotideLength INTEGER,
releaseDate TIMESTAMP,
sourceDatabase VARCHAR(50),
updateDate TIMESTAMP
```

<br>
{name}_genomes has the following information:
<br>

```
accession VARCHAR(50),
genomic_sequence VARCHAR(230000),
```
