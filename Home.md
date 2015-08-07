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

***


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

***

## SQL Expression API

The SQL Expression API allows you to build SQL queries using Python objects and operators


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

***

### Object-Relational API<br>
The API allows to work directly with Python objects without needing to think too much about the SQL that would normally be required to work with them.<br>
let’s describe the database schema you are going to rely on in this section.<br>
Create a model.py file with this content:<br>

    from sqlalchemy import orm
    import datetime
    from sqlalchemy import schema, types

    # define the structure **********************
    metadata = schema.MetaData()

    def now():
        return datetime.datetime.now()

    project_table = schema.Table('project', metadata,
        schema.Column('id', types.Integer,
            schema.Sequence('project_seq_id', optional=True), primary_key=True),
        schema.Column('title', types.Unicode(255), default=u'project'),
        schema.Column('description', types.Text(), nullable=False),
    )
    task_table = schema.Table('task', metadata,
        schema.Column('id', types.Integer,
            schema.Sequence('task_seq_id', optional=True), primary_key=True),
        # one to one relationship
        schema.Column('projectid', types.Integer,
            schema.ForeignKey('project.id'), nullable=False),
        schema.Column('title', types.Unicode(255), default=u''),
        schema.Column('description', types.Text(255), nullable=False),
        schema.Column('created', types.TIMESTAMP(), default=now()),
    )

    # junction table
    taskemployee_table = schema.Table('taskemployee', metadata,
        schema.Column('id', types.Integer,
            schema.Sequence('taskemployee_seq_id', optional=True), primary_key=True),
        schema.Column('taskid', types.Integer, schema.ForeignKey('task.id')),
        schema.Column('employeeid', types.Integer, schema.ForeignKey('employee.id')),
    )
    employee_table = schema.Table('employee', metadata,
        schema.Column('id', types.Integer,
            schema.Sequence('employee_seq_id', optional=True), primary_key=True),
        schema.Column('name', types.Unicode(255), nullable=False, unique=True),
        schema.Column('job_title', types.Unicode(255), nullable=False, unique=True),
    )
    # ***********************************

    # define classes and mappers
    class Project(object):
        pass

    class Task(object):
        pass

    class Employee(object):
        pass

    orm.mapper(Project, project_table, properties={
        'tasks':orm.relation(Task, backref='project')
    })
    orm.mapper(Task, task_table, properties={
        'employees':orm.relation(Employee, secondary=taskemployee_table)
    })
    orm.mapper(Employee, employee_table)

    # ***********************************






