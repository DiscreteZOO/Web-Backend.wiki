# Theme development with `theme-kit`

In the folder `website/theme-kit` run
```shell
gulp watch
```

# Postgres stored procedures

- [Stored Procedures Tutorial](http://www.postgresqltutorial.com/postgresql-stored-procedures/)
- [PL/Python](https://www.postgresql.org/docs/9.1/plpython.html)
- [PL/Python functions](https://www.postgresql.org/docs/9.0/plpython-funcs.html) - example with `pymax`.

Steps:
1. Access `psql` shell as superuser (indicated by `=#` in the prompt).
2. If necessary, run `CREATE EXTENSION plpythonu` on the database.
3. Run the `CREATE FUNCTION` code.