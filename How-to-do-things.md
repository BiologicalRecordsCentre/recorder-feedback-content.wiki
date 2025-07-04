# Tasks

## [Indicia] Getting warehouse ID from email addresses

Sometimes to streamline recorder feedback sign-up, you might use a webform that just asks for name and email, on the basis you can get their external key (e.g. a username) from the users table in the database.

1. Download the names and emails addresses into a `.csv` with column names `name` and `email`. Save this file as `data/users_no_key.csv`
2. Get a SQL query from https://github.com/robin-hutchinson/indicia_reporting/blob/main/user/warehouse_id_from_email_address (private repo) and save as `sql/warehouse_id_from_email_address.sql`
3. Ensure that environmental variables are configured for the database connection. See `R/gather/gather_poms.R` for connection details.
4. Run the utility script with `source(R/util/get_warehouse_id_from_email.R)` 
5. The output will be saved where you have defined `participant_data_file` in `config.yml`
