PostgreSQL is a relational database management system (RDBMS).

## Getting Started

Installation path usually: `/usr/local/pgsql`

### Basic Commands

```sh
# create database
createdb mydb

# drop database
dropdb mydb

# access database
psql mydb
\h     		# help
\q     		# quit
\d <table>	# describe table
\dt+   		# list tables
\dn+		# list schemas
\c 			# info about connection
```

```sql
-- show version
SELECT version();

-- show current user
SELECT session_user, current_user;
```

## Queries

### Views

You can create a view over the query, which gives a name to the query that you can refer to like an ordinary table:

```sql
CREATE VIEW myview AS
    SELECT city, temp_lo, temp_hi, prcp, date, location
        FROM weather, cities
        WHERE city = name;

SELECT * FROM myview;
```

### Transactions

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100.00
    WHERE name = 'Alice';
-- etc etc
COMMIT;
```

It's possible to control the statements in a transaction in a more granular fashion through the use of savepoints:

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100.00
    WHERE name = 'Alice';

SAVEPOINT my_savepoint;

UPDATE accounts SET balance = balance + 100.00
    WHERE name = 'Bob';
-- oops ... forget that and use Wally's account

ROLLBACK TO my_savepoint;

UPDATE accounts SET balance = balance + 100.00
    WHERE name = 'Wally';
COMMIT;
```

### Window Functions

A window function performs a calculation across a set of table rows that are somehow related to the current row.

Window functions do not cause rows to become grouped into a single output row like non-window aggregate calls would. Instead, the rows retain their separate identities. 

```sql
SELECT depname, empno, salary, avg(salary) OVER (PARTITION BY depname) FROM empsalary;
```
```
  depname  | empno | salary |          avg          
-----------+-------+--------+-----------------------
 develop   |     8 |   6000 | 5020.0000000000000000
 develop   |    10 |   5200 | 5020.0000000000000000
 personnel |     5 |   3500 | 3700.0000000000000000
 sales     |     4 |   4800 | 4866.6666666666666667
(4 rows)
```

You can also control the order in which rows are processed by window functions using `ORDER BY` within `OVER`:

```sql
SELECT depname, empno, salary,
       rank() OVER (PARTITION BY depname ORDER BY salary DESC)
FROM empsalary;
```
```
  depname  | empno | salary | rank 
-----------+-------+--------+------
 develop   |     8 |   6000 |    1
 develop   |    10 |   5200 |    2
 develop   |    11 |   5200 |    2
 personnel |     5 |   3500 |    1
 personnel |     2 |   3900 |    2
 personnel |     9 |   4000 |    3
(6 rows)
```

For each row, there is a set of rows within its partition called its window frame:
- since there is no `ORDER BY` in the `OVER` clause, the window frame is the same as the partition, which for lack of `PARTITION` BY is the whole table.

```sql
SELECT salary, sum(salary) OVER () FROM empsalary;
```
```
 salary |  sum  
--------+-------
   5200 | 47100
   5000 | 47100
   4800 | 47100
   6000 | 47100
   5200 | 47100
(5 rows)
```

If we add an ORDER BY clause, we get very different results:

```sql
SELECT salary, sum(salary) OVER (ORDER BY salary) FROM empsalary;
```
```
salary |  sum  
--------+-------
   4800 | 25700
   5000 | 30700
   5200 | 41100
   5200 | 41100
   6000 | 47100
(10 rows)
```

### Inheritance

```sql
CREATE TABLE cities (
  name       text,
  population real,
  elevation  int     -- (in ft)
);

CREATE TABLE capitals (
  state      char(2) UNIQUE NOT NULL
) INHERITS (cities);
```

### Functions

```sql
CREATE FUNCTION concat_lower_or_upper(a text, b text, uppercase boolean DEFAULT false)
RETURNS text
AS
$$
 SELECT CASE
        WHEN $3 THEN UPPER($1 || ' ' || $2)
        ELSE LOWER($1 || ' ' || $2)
        END;
$$
LANGUAGE SQL IMMUTABLE STRICT;
```
```
SELECT concat_lower_or_upper('Hello', 'World');

 concat_lower_or_upper 
-----------------------
 hello world
(1 row)
```

### Generated Columns

A generated column is a special column that is always computed from other columns.

```sql
CREATE TABLE people (
    ...,
    height_cm numeric,
    height_in numeric GENERATED ALWAYS AS (height_cm / 2.54) STORED
);
```

### Constraints

#### Check Constraints

```sql
CREATE TABLE products (
    product_no integer,
    name text,
    price numeric CHECK (price > 0)
);
```

You can also give the constraint a separate name:

```sql
CREATE TABLE products (
    ...,
    price numeric CONSTRAINT positive_price CHECK (price > 0)
);
```

A check constraint can also refer to several columns:

CREATE TABLE products (
    ...,
    price numeric CHECK (price > 0),
    discounted_price numeric CHECK (discounted_price > 0),
    CHECK (price > discounted_price)
);

#### Foreign Keys

```sql
CREATE TABLE orders (
    order_id integer PRIMARY KEY,
    product_no integer REFERENCES products (product_no),
    quantity integer
);

CREATE TABLE t1 (
  a integer PRIMARY KEY,
  b integer,
  c integer,
  FOREIGN KEY (b, c) REFERENCES other_table (c1, c2)
);
```

### Modifying Tables

#### Adding a Column

```sql
ALTER TABLE products ADD COLUMN description text;
```

You can also define constraints on the column at the same time:

```sql
ALTER TABLE products ADD COLUMN description text CHECK (description <> '');
```

#### Removing a Column

```sql
ALTER TABLE products DROP COLUMN description;
```

If the column is referenced by a foreign key constraint of another table, PostgreSQL will not silently drop that constraint. You can authorize dropping everything that depends on the column by adding `CASCADE`:

```sql
ALTER TABLE products DROP COLUMN description CASCADE;
```

#### Adding a Constraint

```sql
ALTER TABLE products ADD CHECK (name <> '');
ALTER TABLE products ADD CONSTRAINT some_name UNIQUE (product_no);
ALTER TABLE products ADD FOREIGN KEY (product_group_id) REFERENCES product_groups;
```

Adding a not-null constraint, which cannot be written as a table constraint:

```sql
ALTER TABLE products ALTER COLUMN product_no SET NOT NULL;
```

#### Removing a Constraint

```sql
ALTER TABLE products DROP CONSTRAINT some_name;
```

This works the same for all constraint types except not-null constraints:

```sql
ALTER TABLE products ALTER COLUMN product_no DROP NOT NULL;
```

#### Renaming a Column

```sql
ALTER TABLE products RENAME COLUMN product_no TO product_number;
```

#### Renaming a Table

```sql
ALTER TABLE products RENAME TO items;
```

## Privileges

- When an object is created, it is assigned an owner. 
- The owner is normally the role that executed the creation statement. 
- For most kinds of objects, the initial state is that only the owner (or a superuser) can do anything with the object. 
- To allow other roles to use it, privileges must be granted.


| Privilege 	| Abbreviation		| Applicable Object Types |
| ------------- | ----------------- | ----------------------- |
| `SELECT`		| r (“read”)		| LARGE OBJECT, SEQUENCE, TABLE (and table-like objects), table column |
| `INSERT`		| a (“append”)		| TABLE, table column |
| `UPDATE`		| w (“write”)		| LARGE OBJECT, SEQUENCE, TABLE, table column |
| `DELETE`		| d					| TABLE |
| `TRUNCATE`	| D					| TABLE |
| `REFERENCES`	| x					| TABLE, table column |
| `TRIGGER`		| t					| TABLE |
| `CREATE`		| C					| DATABASE, SCHEMA, TABLESPACE |
| `CONNECT`		| c					| DATABASE |
| `TEMPORARY`	| T					| DATABASE |
| `EXECUTE`		| X					| FUNCTION, PROCEDURE |
| `USAGE`		| U					| DOMAIN, FOREIGN DATA WRAPPER, FOREIGN SERVER, LANGUAGE, SCHEMA, SEQUENCE, TYPE |

An object can be assigned to a new owner with an `ALTER` command:

```sql
ALTER TABLE table_name OWNER TO new_owner;
```

Superusers can always do this; ordinary roles can only do it if they are both the current owner of the object (or a member of the owning role) and a member of the new owning role.

To assign privileges, the `GRANT` command is used:

```sql
GRANT UPDATE ON accounts TO joe;
```

Writing `ALL` in place of a specific privilege grants all privileges that are relevant for the object type.

The special “role” name `PUBLIC` can be used to grant a privilege to every role on the system.

To revoke a previously-granted privilege, use the `REVOKE` command:

```sql
REVOKE ALL ON accounts FROM PUBLIC;
```

### Row Security Policies

Tables can have row security policies that restrict, on a per-user basis, which rows can be returned inserted, or modified.
- Operations that apply to the whole table, such as `TRUNCATE` and `REFERENCES`, are not subject to row security.

```sql
CREATE TABLE accounts (manager text, company text, contact_email text);

ALTER TABLE accounts ENABLE ROW LEVEL SECURITY;

CREATE POLICY account_managers_policy ON accounts TO managers
    USING (manager = current_user);

CREATE POLICY account_managers_select_policy ON managers
    FOR SELECT
    USING (true);
```

## Schemas

Schemas are analogous to directories at the operating system level, except that schemas cannot be nested.

```sql
CREATE SCHEMA myschema;

CREATE TABLE myschema.mytable (
 ...
);

DROP SCHEMA myschema; -- if it's empty

DROP SCHEMA myschema CASCADE; -- including all contained objects
```

Create a schema owned by someone else:

```sql
CREATE SCHEMA schema_name AUTHORIZATION user_name;
```

### The Public Schema

By default tables (and other objects) are automatically put into a schema named “public”:

```sql
CREATE TABLE products ( ... );
-- is equivalent to CREATE TABLE public.products ( ... );
```

### The Schema Search Path

The system determines which table is meant by following a search path, which is a list of schemas to look in.
- Default: `"$user", public`

Put our new schema in the path:

```sql
SET search_path TO myschema,public;
```

### The System Catalog Schema

In addition to public and user-created schemas, each database contains a `pg_catalog` schema, which contains the system tables and all the built-in data types, functions, and operators.
- `pg_catalog` is always effectively part of the search path.


