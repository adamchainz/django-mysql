=========
Changelog
=========

Unreleased
----------

* Fix ``ListCharField`` and ``SetCharField`` to clone their ``base_field`` in ``deconstruct()``.
  This makes sure we can free memory after migrations run.

* Drop Python 3.10 support.

* Support Python 3.15.

* Switch package build backend from setuptools to `uv_build <https://docs.astral.sh/uv/concepts/build-backend/>`__.
  This makes builds with uv about nine times faster, since uv runs the backend natively, without creating a build environment or spawning a Python process.
  Additionally, source distributions no longer include test files, which setuptools previously included incompletely, missing the files needed to actually run them.

* Add Django 6.1 support.

* Drop Django 4.2 to 5.1 support.

* Drop Python 3.9 support.

* Drop testing for near-EOL MariaDB 10.6.

* Replace the undocumented ``KeyTransformFactory`` and ``IndexLookupFactory`` classes with functions ``key_transform_class()`` and ``index_lookup_class()``, which return ``Transform`` / ``Lookup`` subclasses rather than callables returning instances.
  Relatedly, ``IndexLookup`` now takes its ``index`` from a class attribute rather than its first constructor argument.

* Fix ``MySQLCache.delete()`` to return a bool indicating whether the key was deleted, as per Django's cache API.

  `PR #1209 <https://github.com/adamchainz/django-mysql/pull/1209>`__.

4.19.0 (2025-09-18)
-------------------

* Support Django 6.0.

4.18.0 (2025-09-08)
-------------------

* Support Python 3.14.

* Add testing for new database versions:

  * MariaDB 12.0, 11.8
  * MySQL 8.4 and 9.4.

  Drop testing for EOL versions:

  * MariaDB 10.5
  * MySQL 8.0 and 9.0

  No changes were needed.

4.17.0 (2025-05-13)
-------------------

* Added field classes :class:`~django_mysql.models.TinyIntegerField` and
  :class:`~django_mysql.models.PositiveTinyIntegerField` that use MySQL’s one-byte
  ``TINYINT`` data type.

4.16.0 (2025-02-06)
-------------------

* Support Django 5.2.

4.15.0 (2024-10-29)
-------------------

* Drop Django 3.2 to 4.1 support.

* Drop Python 3.8 support.

* Support Python 3.13.

* Add testing for MariaDB 10.11 and 11.4, and MySQL 9.0.
  Drop testing for EOL MariaDB 10.7 and 10.8.
  No changes were needed.

4.14.0 (2024-06-19)
-------------------

* Support Django 5.1.

* Drop support for MariaDB 10.4.
  It is no longer maintained and  Django 5.1 does not support it.

4.13.0 (2024-04-26)
-------------------

* Lazily import ``django.test`` to reduce import time.

  Thanks to Angus Holder in `PR #1084 <https://github.com/adamchainz/django-mysql/pull/1084>`__.

4.12.0 (2023-10-11)
-------------------

* Support Django 5.0.

4.11.0 (2023-07-10)
-------------------

* Drop Python 3.7 support.

4.10.0 (2023-06-16)
-------------------

* Support Python 3.12.

4.9.0 (2023-02-25)
------------------

* Support Django 4.2.

* Drop support for MySQL 5.7 and MariaDB 10.3.
  They will both reach EOL this year, and Django 4.2 does not support them.

4.8.0 (2022-12-06)
------------------

* Make ``MySQLCache.touch()`` return ``True`` if the key was touched, ``False`` otherwise.
  This return value was missing since the method was added for Django 2.1.

* Fix a bug where set fields’ ``contains`` lookups would put SQL parameters in the wrong order.

* Remove deprecated database functions which exist in Django 3.0+:

  * ``Sign``
  * ``MD5``
  * ``SHA1``
  * ``SHA2``.

4.7.1 (2022-08-11)
------------------

* Ensure that changing ``choices`` on an ``EnumField`` triggers a migration on Django 4.1.

4.7.0 (2022-06-05)
------------------

* Support Python 3.11.

* Support Django 4.1.

* Drop support for MariaDB 10.2, as it is end of life.


4.6.0 (2022-05-10)
------------------

* Drop support for Django 2.2, 3.0, and 3.1.

* Support MariaDB 10.7 and 10.8.

* Drop ``django_mysql.utils.connection_is_mariadb``. On Django 3.0+ you can
  simply check:

  .. code-block:: python

      connection.vendor == "mysql" and connection.mysql_is_mariadb

* Deprecate database functions which exist in Django 3.0+:

  * ``Sign``
  * ``MD5``
  * ``SHA1``
  * ``SHA2``

4.5.0 (2022-01-23)
------------------

* Drop ``pt_fingerprint()``.
  Its complicated threading code leaked processes.
  Switch to calling ``pt-fingerprint`` directly with ``subprocess.run()`` instead.

* Add model ``FixedCharField`` for storing fixed width strings
  using a ``CHAR`` type.

  Thanks to Caleb Ely in `PR #883 <https://github.com/adamchainz/django-mysql/pull/883>`__.

4.4.0 (2022-01-10)
------------------

* Drop Python 3.6 support.

4.3.0 (2021-12-07)
------------------

* Fix ``DynamicField.deconstruct()`` to correctly handle ``blank``.

* Make JSON database functions work on MariaDB.

4.2.0 (2021-10-05)
------------------

* Support Python 3.10.

4.1.0 (2021-09-28)
------------------

* Support Django 4.0.

4.0.0 (2021-08-24)
------------------

* Test with MariaDB 10.6.

* Add type hints.

* Drop support for MySQL 5.6 and MariaDB 10.1, as they are both end of life.

* Drop ``fix_datetime_columns`` management command, which was useful when
  upgrading from MySQL < 5.6.

* Drop check for strict mode (``django_mysql.W001``) as this is now included
  in Django itself since version 1.10.

* Drop the ``Greatest``, ``Least``, ``Abs``, ``Ceiling``, ``Floor`` and
  ``Round`` database functions as they exist in Django core now. Swap to
  importing them from ``django.db.models.functions``.

* Drop ``JSONField`` model and form fields. Django 3.1 provides a ``JSONField``
  implementation that works with all database backends, use that instead. If
  you are on an earlier version of Django, use
  `django-jsonfield-backport <https://pypi.org/project/django-jsonfield-backport/>`__.

* Make JSON database functions work with Django’s ``JSONField``, and the
  backport. They remain MySQL only.

* Drop HANDLER functionality. This was not particularly robustly implemented
  and is somewhat dangerous to use due to its potential for dirty reads.

3.12.0 (2021-06-11)
-------------------

* Fix index hints for tables with aliases.

  Thanks to Henrik Aarnio in `PR #786 <https://github.com/adamchainz/django-mysql/pull/786>`__.

* Stop distributing tests to reduce package size. Tests are not intended to be
  run outside of the tox setup in the repository. Repackagers can use GitHub's
  tarballs per tag.

3.11.1 (2021-01-26)
-------------------

* Pass the ``chunk_size`` argument through in ``QuerySetMixin.iterator()``.
  (`Issue #752 <https://github.com/adamchainz/django-mysql/issues/752>`__)

3.11.0 (2021-01-25)
-------------------

* Support Django 3.2.

* Rework system checks for Django 3.1, which made database checks optional. To
  run the checks you now need to pass the ``--database`` argument to the
  ``check`` command, for example ``python manage.py check --database default``.

3.10.0 (2020-12-09)
-------------------

* Drop Python 3.5 support.
* Support Python 3.9.
* Deprecate the ``Greatest``, ``Least``, ``Abs``, ``Ceiling``, ``Floor`` and
  ``Round`` database functions as they exist in Django core now. Using the
  Django-MySQL versions now triggers a ``DeprecationWarning``.
* Deprecate ``JSONField``. Django 3.1 provides a ``JSONField`` implementation
  that works with all database backends, use that instead. If you are on an
  earlier version of Django, use
  `django-jsonfield-backport <https://pypi.org/project/django-jsonfield-backport/>`__.

3.9.0 (2020-10-11)
------------------

* Move license from BSD to MIT License.
* Fix form JSONField for to not use the ``ensure_ascii`` flag, making it
  support all unicode characters.

3.8.1 (2020-07-27)
------------------

* Fix one more RemovedInDjango40Warning message for django.utils.translation.

3.8.0 (2020-07-27)
------------------

* Drop Django 2.0 and 2.1 support.
* Test with MariaDB 10.5.
* Drop testing with MariaDB 10.0 (Django only officially supports MariaDB
  10.1+ anyway).
* Fix RemovedInDjango40Warning messages for django.utils.translation.

3.7.1 (2020-06-24)
------------------

* Fix query rewriting to install for recreated database connections.
  (`Issue #677 <https://github.com/adamchainz/django-mysql/issues/677>`__)

3.7.0 (2020-06-15)
------------------

* Add Django 3.1 support.

3.6.0 (2020-06-09)
------------------

* Changed query rewriting to use Django's database instrumentation.
  (`Issue #644 <https://github.com/adamchainz/django-mysql/issues/644>`__)
* Added ``JSONIn`` lookup which only works with literal values (not with
  expressions nor subqueries).
* Fix ``JSONContains`` to make it work with scalar values again.
  (`PR #668 <https://github.com/adamchainz/django-mysql/pull/668>`__).

3.5.0 (2020-05-04)
------------------

* Add MySQL 8 support.

3.4.0 (2020-04-16)
------------------

* Prevent ``collections.abc.Sequence`` warning.
* Drop Django 1.11 support. Only Django 2.0+ is supported now.
* Prevent ``JSONField`` from adding ``CAST(... AS JSON)`` for ``str``, ``int``,
  and ``float`` objects.

3.3.0 (2019-12-10)
------------------

* Update Python support to 3.5-3.8.
* Converted setuptools metadata to configuration file. This meant removing the
  ``__version__`` attribute from the package. If you want to inspect the
  installed version, use
  ``importlib.metadata.version("django-mysql")``
  (`docs <https://docs.python.org/3.8/library/importlib.metadata.html#distribution-versions>`__ /
  `backport <https://pypi.org/project/importlib-metadata/>`__).
* Fix ``GroupConcat`` to work with both ``separator`` and ``ordering`` set.
  (`PR #596 <https://github.com/adamchainz/django-mysql/pull/596>`__).

3.2.0 (2019-06-14)
------------------

* Update Python support to 3.5-3.7, as 3.4 has reached its end of life.

* Always cast SQL params to tuples in ORM code.

3.1.0 (2019-05-17)
------------------

* Remove authors file and documentation page. This was showing only 4 out of
  the 17 total contributors.

* Tested on Django 2.2. No changes were needed for compatibility.

3.0.0.post1 (2019-03-05)
------------------------

* Remove universal wheel. Version 3.0.0 has been pulled from PyPI after being
  up for 3 hours to fix mistaken installs on Python 2.

3.0.0 (2019-03-05)
------------------

* Drop Python 2 support, only Python 3.4+ is supported now.

2.5.0 (2019-03-03)
------------------

* Drop Django 1.8, 1.9, and 1.10 support. Only Django 1.11+ is supported now.

2.4.1 (2018-08-18)
------------------

* Django 2.1 compatibility - no code changes were required, releasing for PyPI
  trove classifiers and documentation.

2.4.0 (2018-07-31)
------------------

* Added ``JSONArrayAppend`` database function that wraps the respective
  JSON-modifying function from MySQL 5.7.

2.3.1 (2018-07-22)
------------------

* Made ``EnumField`` escape its arguments in a ``pymysql``-friendly fashion.

2.3.0 (2018-06-19)
------------------

* Started testing with MariaDB 10.3.

* Changed ``GlobalStatus.wait_until_load_low()`` to increase the default number
  of allowed running threads from 5 to 10, to account for the new default
  threads in MariaDB 10.3.

* Added ``encoder`` and ``decoder`` arguments to ``JSONField`` for customizing
  the way JSON is encoded and decoded from the database.

* Added a ``touch`` method to the ``MySQLCache`` to refresh cache keys, as
  added in Django 2.1.

* Use a temporary database connection in system checks to avoid application
  startup stalls.

2.2.2 (2018-04-24)
------------------

* Fixed some crashes from ``DynamicField`` instances without explicit ``spec``
  definitions.
* Fixed a crash in system checks for ``ListCharField`` and ``SetCharField``
  instances missing ``max_length``.

2.2.1 (2018-04-14)
------------------

* Fixed ``JSONField.deconstruct()`` to not break the path for subclasses.

2.2.0 (2017-12-04)
------------------

* Add ``output_field`` argument to ``JSONExtract`` function.
* Improved DB version checks for ``JSONField`` and ``DynamicField`` so you can
  have just one connection that supports them.
* Django 2.0 compatibility.

2.1.1 (2017-10-10)
------------------

* Changed subprocess imports for compatibility with Google App Engine.
* (Insert new release notes below this line)
* Made ``MySQLCache.set_many`` return a list as per Django 2.0.

2.1.0 (2017-06-11)
------------------

* Django 1.11 compatibility
* Some fixes to work with new versions of ``mysqlclient``

2.0.0 (2017-05-28)
------------------

* Fixed ``JSONField`` model field string serialization. This is a small
  backwards incompatible change.

  Storing strings mostly used to crash with MySQL error -1 "error totally
  whack", but in the case your string was valid JSON, it would store it as
  a JSON object at the MySQL layer and deserialize it when returned. For
  example you could do this:

  .. code-block:: pycon

      >>> mymodel.attrs = '{"foo": "bar"}'
      >>> mymodel.save()
      >>> mymodel = MyModel.objects.get(id=mymodel.id)
      >>> mymodel.attrs
      {'foo': 'bar'}

  The new behaviour now correctly returns what you put in:

  .. code-block:: pycon

      >>> mymodel.attrs
      '{"foo": "bar"}'

* Removed the ``connection.is_mariadb`` monkey patch. This is a small backwards
  incompatible change. Instead of using it, use
  ``django_mysql.utils.connection_is_mariadb``.

1.2.0 (2017-05-14)
------------------

* Only use Django's vendored six (``django.utils.six``). Fixes usage of
  ``EnumField`` and field lookups when ``six`` is not installed as a
  standalone package.
* Added ``JSONInsert``, ``JSONReplace`` and ``JSONSet`` database functions that
  wraps the respective JSON-modifying functions from MySQL 5.7.
* Fixed ``JSONField`` to work with Django's serializer framework, as used in
  e.g. ``dumpdata``.
* Fixed ``JSONField`` form field so that it doesn't overquote inputs when
  redisplaying the form due to invalid user input.

1.1.1 (2017-03-28)
------------------

* Don't allow NaN in ``JSONField`` because MySQL doesn't support it

1.1.0 (2016-07-22)
------------------

* Dropped Django 1.7 support
* Made the query hint functions raise ``RuntimeError`` if you haven't activated
  the query-rewriting layer in settings.

1.0.9 (2016-05-12)
------------------

* Fixed some features to work when there are non-MySQL databases configured
* Fixed ``JSONField`` to allow control characters, which MySQL does - but not
  in a top-level string, only inside a JSON object/array.

1.0.8 (2016-04-08)
------------------

* ``SmartChunkedIterator`` now fails properly for models whose primary key is a
  non-integer foreign key.
* ``pty`` is no longer imported at the top-level in ``django_mysql.utils``,
  fixing Windows compatibility.


1.0.7 (2016-03-04)
------------------

* Added new ``JSONField`` class backed by the JSON type added in MySQL 5.7.
* Added database functions ``JSONExtract``, ``JSONKeys``, and ``JSONLength``
  that wrap the JSON functions added in MySQL 5.7, which can be used with the
  JSON type columns as well as JSON data held in text/varchar columns.
* Added ``If`` database function for simple conditionals.


1.0.6 (2016-02-26)
------------------

* Now MySQL 5.7 compatible
* The final message from ``SmartChunkedIterator`` is now rounded to the nearest
  second.
* ``Lock`` and ``TableLock`` classes now have ``acquire`` and ``release()``
  methods for using them as normal objects rather than context managers

1.0.5 (2016-02-10)
------------------

* Added ``manage.py`` command ``fix_datetime_columns`` that outputs the SQL
  necessary to fix any ``datetime`` columns into ``datetime(6)``, as required
  when upgrading a database to MySQL 5.6+, or MariaDB 5.3+.
* ``SmartChunkedIterator`` output now includes the total time taken and number
  of objects iterated over in the final message.


1.0.4 (2016-02-02)
------------------

* Fixed the new system checks to actually work


1.0.3 (2016-02-02)
------------------

* Fixed ``EnumField`` so that it works properly with forms, and does not accept
  the ``max_length`` argument.
* ``SmartChunkedIterator`` output has been fixed for reversed iteration, and
  now includes a time estimate.
* Added three system checks that give warnings if the MySQL configuration can
  (probably) be improved.


1.0.2 (2016-01-24)
------------------

* New function ``add_QuerySetMixin`` allows adding the ``QuerySetMixin`` to
  arbitrary ``QuerySet``\s, for when you can't edit a model class.
* Added field class ``EnumField`` that uses MySQL's ``ENUM`` data type.

1.0.1 (2015-11-18)
------------------

* Added ``chunk_min`` argument to ``SmartChunkedIterator``

1.0.0 (2015-10-29)
------------------

* Changed version number to 1.0.0 to indicate maturity.
* Added ``DynamicField`` for using MariaDB's Named Dynamic Columns, and related
  database functions ``ColumnAdd``, ``ColumnDelete``, and ``ColumnGet``.
* ``SmartChunkedIterator`` with ``report_progress=True`` correctly reports
  'lowest pk so far' when iterating in reverse.
* Fix broken import paths during ``deconstruct()`` for subclasses of all
  fields: ``ListCharField``, ``ListTextField``, ``SetCharField``,
  ``SetTextField``, ``SizedBinaryField`` and ``SizedTextField``
* Added XML database functions - ``UpdateXML`` and ``XMLExtractValue``.

0.2.3 (2015-10-12)
------------------

* Allow ``approx_count`` on QuerySets for which only query hints have been used
* Added index query hints to ``QuerySet`` methods, via query-rewriting layer
* Added ``ordering`` parameter to ``GroupConcat`` to specify the ``ORDER BY``
  clause
* Added index query hints to ``QuerySet`` methods, via query-rewriting layer
* Added ``sql_calc_found_rows()`` query hint that calculates the total rows
  that match when you only take a slice, which becomes available on the
  ``found_rows`` attribute
* Made ``SmartChunkedIterator`` work with ``reverse()``'d ``QuerySet``\s

0.2.2 (2015-09-03)
------------------

* ``SmartChunkedIterator`` now takes an argument ``chunk_size`` as the initial
  chunk size
* ``SmartChunkedIterator`` now allows models whose primary key is a
  ``ForeignKey``
* Added ``iter_smart_pk_ranges`` which is similar to ``iter_smart_chunks`` but
  yields only the start and end primary keys for each chunks, in a tuple.
* Added prefix methods to ``MySQLCache`` - ``delete_with_prefix``,
  ``get_with_prefix``, ``keys_with_prefix``
* Added ``Bit1BooleanField`` and ``NullBit1BooleanField`` model fields that
  work with boolean fields built by other databases that use the ``BIT(1)``
  column type

0.2.1 (2015-06-22)
------------------

* Added Regexp database functions for MariaDB - ``RegexpInstr``,
  ``RegexpReplace``, and ``RegexpSubstr``
* Added the option to not limit the size of a ``MySQLCache`` by setting
  ``MAX_ENTRIES`` = -1.
* ``MySQLCache`` performance improvements in `get`, `get_many`, and `has_key`
* Added query-rewriting layer added which allows the use of MySQL query hints
  such as ``STRAIGHT_JOIN`` via QuerySet methods, as well as adding label
  comments to track where queries are generated.
* Added ``TableLock`` context manager

0.2.0 (2015-05-14)
------------------

* More database functions added - ``Field`` and its complement ``ELT``,
  and ``LastInsertId``
* Case sensitive string lookup added as to the ORM for ``CharField`` and
  ``TextField``
* Migration operations added - ``InstallPlugin``, ``InstallSOName``, and
  ``AlterStorageEngine``
* Extra ORM aggregates added - ``BitAnd``, ``BitOr``, and ``BitXor``
* ``MySQLCache`` is now case-sensitive. If you are already using it, an upgrade
  ``ALTER TABLE`` and migration is provided at `the end of the cache docs
  <https://django-mysql.readthedocs.io/en/latest/cache.html>`_.
* (MariaDB only) The ``Lock`` class gained a class method ``held_with_prefix``
  to query held locks matching a given prefix
* ``SmartIterator`` bugfix for chunks with 0 objects slowing iteration; they
  such chunks most often occur on tables with primary key "holes"
* Now tested against Django master for cutting edge users and forwards
  compatibility

0.1.10 (2015-04-30)
-------------------

* Added the ``MySQLCache`` backend for use with Django's caching framework, a
  more efficient version of ``DatabaseCache``
* Fix a ``ZeroDivision`` error in ``WeightedAverageRate``, which is used in
  smart iteration

0.1.9 (2015-04-20)
------------------

* ``pt_visual_explain`` no longer executes the given query before fetching its
  ``EXPLAIN``
* New ``pt_fingerprint`` function that wraps the ``pt-fingerprint`` tool
  efficiently
* For ``List`` fields, the new ``ListF`` class allows you to do atomic append
  or pop operations from either end of the list in a single query
* For ``Set`` fields, the new ``SetF`` class allows you to do atomic add or
  remove operatiosn from the set in a single query
* The ``@override_mysql_variables`` decorator has been introduced which makes
  testing code with different MySQL configurations easy
* The ``is_mariadb`` property gets added onto Django's MySQL ``connection``
  class automatically
* A race condition in determining the minimum and maximum primary key values
  for smart iteration was fixed.


0.1.8 (2015-03-31)
------------------

* Add ``Set`` and ``List`` fields which can store comma-separated sets and
  lists of a base field with MySQL-specific lookups
* Support MySQL's ``GROUP_CONCAT`` as an aggregate!
* Add a ``functions`` module with many MySQL-specific functions for the new
  Django 1.8 database functions feature
* Allow access of the global and session status for the default connection from
  a lazy singleton, similar to Django's ``connection`` object
* Fix a different recursion error on ``count_tries_approx``


0.1.7 (2015-03-25)
------------------

* Renamed ``connection_name`` argument to ``using`` on ``Lock``,
  ``GlobalStatus``, and ``SessionStatus`` classes, for more consistency with
  Django.
* Fix recursion error on ``QuerySetMixin`` when using ``count_tries_approx``


0.1.6 (2015-03-21)
------------------

* Added support for ``HANDLER`` statements as a ``QuerySet`` extension
* Now tested on Django 1.8
* Add ``pk_range`` argument for 'smart iteration' code


0.1.5 (2015-03-11)
------------------

* Added ``manage.py`` command ``dbparams`` for outputting database parameters
  in formats useful for shell scripts


0.1.4 (2015-03-10)
------------------

* Fix release process


0.1.3 (2015-03-08)
------------------

* Added ``pt_visual_explain`` integration on ``QuerySet``
* Added soundex-based field lookups for the ORM


0.1.2 (2015-03-01)
------------------

* Added ``get_many`` to ``GlobalStatus``
* Added ``wait_until_load_low`` to ``GlobalStatus`` which allows you to wait
  for any high load on your database server to dissipate.
* Added smart iteration classes and methods for ``QuerySet``\s that allow
  efficient iteration over very large sets of objects slice-by-slice.

0.1.1 (2015-02-23)
------------------

* Added ``Model`` and ``QuerySet`` subclasses which add the ``approx_count``
  method

0.1.0 (2015-02-12)
---------------------

* First release on PyPI
* ``Lock``\s
* ``GlobalStatus`` and ``SessionStatus``
