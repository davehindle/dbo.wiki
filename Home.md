# DBO
The purpose of the DBO project is to construct an abstraction library for php to satisfy the following objectives:

1. Make application code portable between database back-ends;

2. Remove the need for writing raw SQL statements;

3. Limit the number of sections of code accessing the database directly to a minimum and thereby allow protection from hackers in one place.

## Class Documentation

You can view the class documentation [here](http://davehindle.github.io/dbo/docs/html/index.html).

## Implementation
The code is split over a number of library modules: one general module (dbo.php) containing the definitions of the main classes and one for each back end (mysql.php, mysqli.php, pgsql.php, etc).

The central class is entity. One of these is created for every table with which your code needs to interact and for each join you create. A base entity is constructed using a database 'store' object along with the table name and optional schema name (note that a schema is the same thing as a mysql database and a postgres schema - it is not the same as a postgres database).

So, to create an entity object for a _people_ table in the _staff_ schema of a _company_ database, you may write:

`$p = new entity(new store($user, $pass, 'company'), 'people');`

Note that the database name (_company_) does nothing when using a MySQL database.

The _entity_ class comes with a number of methods that allow the coder to interact with the data.

### The _entity_ class

The _entity_ class provides the following methods to enable the coder to interact with the database: _data_, _addFilter_, _clearFilters_, _setValue_, _clearValues_, _create_, _modify_, _remove_, and _join_.

The _data_ method returns an array containing all the data _relevant_ to the entity. The relevance concept refers to what filters have been applied to the entity. It is through the use of filters that we identify what data we are interested in.

For example, a table _staff_ contains a _forename_ column and a _surname_ column. The table contains a record for John Smith, Peter Jones and Paul Adams. We can create an entity for this table as follows:

`$staff = new entity(new store($user, $pass), 'staff')`

Note that in this case the schema has not been passed to the store object - this means use the default schema for the user.

To get all the data relating to all staff with the surname 'Jones' we need to apply a filter. Any number of filters may be applied to an entity. When the relevant data is retrieved using the _data_ method we get any data that meets any of the filters (the SQL _OR_ condition).

Each filter is constructed using any number of constraints. To meet the criteria of any one filter, the data must meet all its constraints (the SQL _AND_ condition).

Our filter is constructed as follows:

`$f = new filter();`

`$f->add(new constraint('surname', 'Jones'));`

`$staff->addFilter($f);`

We can of course write:

`$staff->addFilter(new filter(new constraint('surname', 'Jones')));`

And now, when we call:

`$staff->data();`

We get an array containing a single record (for Peter Jones).

In the above examples we have used the default operator (which is equality). We can specify one of a number of operators using constants in constraint, as follows:

`$c = new constraint($column, $value, constraint::EQ);`

Currently defined operators are:

* constraint::EQ (equal - the default)

* constraint::LT (less than)

* constraint::GT (greater than)

* constraint::LTE (less than or equal)

* constraint::GTE (greater than or equal)

* constraint::NE (not equal)

For null values, use the constraint::NULL value (and constraint::EQ for IS NULL and constraint::NE for IS NOT NULL).

### Joining

As mentioned above, the entity class also allows joining with another entity. This is done using the join method. This simply states the object with which to join and an array of column pairs over which the join is done. It looks like this:

`$j = $e1->join($e2, array('e1id', 'e2id'));`

Note that the array of column pairs are written with the outer entity's column names first and the joined entity's column names second.

This method itself returns an entity, so we can use the other entity methods:

`$e1->join($e2, array('e1id', 'e2id'))->data();`

Note that joined objects are asymmetrical such that $e1->join($e2...) does not produce the same entity as $e2->join($e1...). This is to simplify the implementation and use of DBO (see _join chains_ below). You should think as the result of a join operations as an object representing the object issuing the join combined with only enough information from the object with which it has been joined to enable a join query to be constructed.

### Join chains

This is a very important concept. To keep the syntax and code simple, there are limits on how a multi-table join can be constructed. In basic terms, you _can_ do this:

`$j1 = $e2->join($e1, array('e2fk1', 'e1pk'));`

`$j2 = $e3->join($j1, array('e3pk', 'e2fk2'));`

But you _cannot_ do this:

`$j1 = $e1->join($e2, array('e1pk', 'e2fk1));`

`$j2 = $j1->join($e3, array('e2fk2', 'e3pk));`

To correctly perform a multi-table join, break down your join into a _chain_ and then create joins for each _link_ in the chain. For example, we need to join entities e1, e2 and e3. Entities e1 and e2 have attributes in common and e2 and e3 have common attributes. We can write the join chain as:

`e1 -> e2 -> e3 -> e4 -> e5`

In dbo we write the links so they read in the reverse order:

`$j1 = $e2->join($e1, ..);`

`$j2 = $e3->join($j1, ..);`

`$j3 = $e4->join($j2, ..);`

`$j4 = $e5->join($j3, ..);`

or

`$j4 = $e5->join($e4->join($e3->join($e2->join($e1, ..), ..), ..), ..);`

Notice here that the join method owned by a joined entity should not be used:

`$j1 = $j2->join($e1, ..); // This is not allowed` 

Some coders will find join chaining confusing or irritating but their code will be easier to understand if they do follow the rule so there is currently no plan to relax this restriction.

The Join Chaining constraints means that it is not possible to create a _branching_ join, whereby entity e1 is joined with both e2 _and_ e3. But it will usually be possible to rewrite this as a linear chain: e2 -> e1 -> e3.

### Modifying data

We can create, remove and modify data using the _addFilters_, _setValue_, _create_, _remove_ and _modify_ methods. Filters are used to limit the scope of a _remove_ or _modify_ operation and the data created using _create_ and _modify_ is specified using _setValue_, as in the following examples:

`$staff = new entity($store, 'staff);`

`$staff->addFilter(new condition('surname', 'Jones'));`

`$staff->remove(); // will delete all records with surname='Jones'`

`$staff->clearFilters(); // to remove this now redundant filter`

`$staff->setValue('forename', 'Paul');`

`$staff->setValue('surname', 'Jones');`

`$staff->create(); // inserts a record for Paul Jones`

`$staff->clearValues();`

`$staff->addFilter(new condition('surname', 'Jones'));`

`$staff->setValue('forename', 'Peter');`

`$staff->modify(); // updates the new record to be Peter Jones`

