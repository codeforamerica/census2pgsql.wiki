Now that we've cloned the census2pgsql project and downloaded the census data, we can start putting into PostGIS. You'll notice that our `census2pgsql/data` directory is now full of files ending in .pl. These are the raw census files. Each state has three files that looks like this, where XX is a state abbreviation:
* XXgeo2010.pl
* XX000012010.pl
* XX000022010.pl
They're just text so feel free to take a look at them in your favorite text editor or by typing something like `less  akgeo2010.pl`.

## Parse the PL Files
The first step is to parse these files into something a little more useable. We're going to merge the files for each state into a single tab-delimited file using a Ruby script.

1. Change your working directory `ruby` by typing `cd ../ruby`, assuming that you're still in the `data` from the previous instructions.
1. Type `ruby merge_flat_files.rb` to start merging the census files. This is going to take the three files for each state and merge them into a single tab-delimited file called XX_merged.csv, where XX is the state abbreviation. These files will live in the `data` directory. 
1. Go on to the next section and get the database setup. **These are very big files so it will take a long time to parse, up to a few hours depending on your hardware.** 

#### Section Summary
```
cd ../ruby
ruby merge_flat_files.rb
```

## Setup the Database
Cool, so let's get our database setup while those files are parsing. These directions assume that Postgres is running on same host. You can specify the Postgres host, port, and other things. Typing `man psql` is very helpful.

1. Create a new database. You can do this via the command line by typing `createdb -U myusername census2010`. This will login to Postgres with the `myusername` user and create a database called census2010. More helpful info can be found [here](http://developer.postgresql.org/pgdocs/postgres/tutorial-createdb.html).
1. Great. Let's create a new table in our database. We created a handy SQL script to do all of that for you. First go from the `ruby` directory to the `sql` directory. `cd ../sql`
1. Now run the SQL script by typing `psql -d test -U postgres -f create_census_tables.sql`.