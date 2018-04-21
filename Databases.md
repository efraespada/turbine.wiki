Turbine has been designed for working with big JSON databases. For that, data is distributed in collections.

Databases are created on `data/` folder. Collections are stored inside database folder.


### Collections
When JSON databases are big, work with them recursively produces `stack call` errors. Collections allow database management by distributing their content in multiple files, speeding up the query and data manipulation.
 
<p align="center"><img width="37%" vspace="20" src="https://github.com/efraespada/turbine/raw/feature/collections/images/databases.png"></p>
