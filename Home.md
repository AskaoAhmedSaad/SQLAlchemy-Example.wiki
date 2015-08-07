Welcome to the SQLAlchemy tutrial example wiki!

**Engine API**<br>
-create connections to the database<br>
-send SQL statements<br>
-retrieve results<br>
see test_engine.py:-

    from sqlalchemy.engine import create_engine

    #create connections to the database
    engine = create_engine('mysql://user:pass@host/db')
    #for sqlite
    #engine = create_engine('sqlite:///:memory:', echo=True)
    connection = engine.connect()

    # send SQL statements
    connection.execute(
        """
        CREATE TABLE employees (
            id INT AUTO_INCREMENT PRIMARY KEY,
            name VARCHAR(255) NOT NULL,
            job_title VARCHAR(255) NOT NULL
        );
        """
    )
    connection.execute(
        """
        INSERT INTO employees (name, job_title) VALUES ("askao", "developer");
        """
    )

    # retrieve results
    result = connection.execute("SELECT name FROM employees")
    # print table rows
    for row in result:
        print "name:", row['name']
    connection.close()


**Metadata**<br>
The metadata object holds all the information about the tables, columns, types, foreign keys, indexes, and sequences that make up the database structure.<br>

The metadata object can be used to create the tables in the database. For this bind the metadata to an engine, and call its create_all method.<br>
see test_metadata.py:
    from sqlalchemy import schema, types

    metadata = schema.MetaData()

    project_table = schema.Table('project', metadata,
        schema.Column('id', types.Integer, primary_key=True),
        schema.Column('title', types.Unicode(255), default=u'Untitled project'),
        schema.Column('description', types.Text(), default=u''),
    )
    for t in metadata.sorted_tables:
        print "Table name: ", t.name
        print "t is project_table: ", t is project_table

    for column in project_table.columns:
        print "Column Table type: ", column.type

    from sqlalchemy.engine import create_engine

    engine = create_engine('mysql://user:pass@host/db', echo=True)
    metadata.bind = engine

    metadata.create_all(checkfirst=True)

**Selecting**<br>
see sqlexpression_selecting.py:<br>
    
    from test_metadata_and_types import engine, project_table
    from sqlalchemy.sql import select
    from sqlalchemy.sql import and_, or_, not_

    # get connection pool of connections
    connection = engine.connect()
    print '**** select all (with no conditions) *****'
    s = select([project_table])
    result = connection.execute(s)
    for row in result:
        print row

    print '**** select with conditions*****'
    s = select([project_table], and_(project_table.c.id<=5, project_table.c.title.like(u'pro%')))
    s = s.order_by(project_table.c.title.desc(), project_table.c.id)
    result = connection.execute(s)
    # print result
    print result.fetchall()

    connection.close()

**Updating**<br>
see sqlexpression_updating.py:<br>

    from test_metadata_and_types import engine, project_table
    from sqlalchemy import update

    # get connection pool of connections
    connection = engine.connect()

    u = update(project_table, project_table.c.title==u'project 1')
    connection.execute(u, title=u"project_1")

    connection.close()

**Deleting**<br>
see sqlexpression_deleting.py:<br>

    from test_metadata_and_types import engine, project_table
    from sqlalchemy import delete

    # get connection pool of connections
    connection = engine.connect()

    d = delete(project_table, project_table.c.id==1)
    connection.execute(d)

    connection.close()






