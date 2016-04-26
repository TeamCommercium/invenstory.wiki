Use the [knex](http://www.knex.js) library to create and seed the database.

If you set an environment variable `InvenAMZN` and assign your amazon profile id as its value, this will be populated as user #1 in the seed data. The development database is sqlite3, which must be installed on your machine for this to work.

To setup the db tables, run the following command from the site root.

    ./node_modules/.bin/knex migrate:latest

To seed the data, run the following command from the site root:

    ./node_modules/.bin/knex seed:run`
