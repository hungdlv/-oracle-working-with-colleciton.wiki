### Creating a Varray type within a schema.
A varray type is created with the CREATE TYPE statement.
```
CREATE OR REPLACE TYPE <MYTYPE_NAME> IS VARRAY(N) OF <ELEMENT_TYPE> [NOT NULL];
```

#### For example,
```sql
CREATE OR REPLACE TYPE mytype_va IS VARRAY(5) OF VARCHAR2(100);
```

### The basic syntax for creating a VARRAY type within a PL/SQL block is
```
TYPE <MYTYPE_NAME> IS VARRAY OF <ELEMENT_TYPE> [NOT NULL];
```

#### For example,
```sql
DECLARE
  TYPE items_va IS VARRAY(5) of VARCHAR2(100) ;
  l_items_va  items_va := items_va();
  l_mytype_va mytype_va := mytype_va('TÝ', 'TÈO', 'TỦN');
  
BEGIN
  DBMS_OUTPUT.PUT_LINE( 'l_items_va count is '||l_items_va.COUNT);
  DBMS_OUTPUT.PUT_LINE( 'l_mytype_va count is '||l_mytype_va.COUNT);
END;
```