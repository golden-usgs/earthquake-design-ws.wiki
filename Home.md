Welcome to the earthquake-design-ws wiki!

# Database

## Running Container

docker run --name postgres-postgis -p 5432:5432 -e POSTGRES_USER=usdesign -e POSTGRES_PASSWORD=usdesign -e POSTGRES_DB=usdesign -v /path/to/psql-data:/var/lib/postgresql/data -d mdillon/postgis

## Connect using:

* Username: postgres (unless -e POSTGRES_USER)
* Password: (-e POSTGRES_PASSWORD={DB_PASSWORD})
* Database: postgres (unless -e POSTGRES_DB)

## Running the Data Loader

* node src/lib/db/load_data.js 