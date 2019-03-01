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

#### For other example, using Extend
```sql
DECLARE
  TYPE sachs_rec IS RECORD( sach_name  sachs.sach_name%TYPE,
                                count  NUMBER);
  TYPE sachs_va IS VARRAY(3) of sachs_rec ;
  l_sachs_va  sachs_va := sachs_va();
 
BEGIN
  l_sachs_va.EXTEND; 
  l_sachs_va(l_sachs_va.LAST).sach_name := 'LAP TRINH CSDL';
  l_sachs_va(l_sachs_va.LAST).count := 1;

  l_sachs_va.EXTEND; 	
  l_sachs_va(l_sachs_va.LAST).sach_name := 'TRIET HOC MAC-LENIN';
  l_sachs_va(l_sachs_va.LAST).count := 2;
  
  l_sachs_va.EXTEND; 	
  l_sachs_va(l_sachs_va.LAST).sach_name := 'C++';
  l_sachs_va(l_sachs_va.LAST).count := 3;

  DBMS_OUTPUT.PUT_LINE( l_sachs_va(1).sach_name);
  DBMS_OUTPUT.PUT_LINE( l_sachs_va.COUNT);
   
END;
```

#### For other example, using Extend(n)
```sql
DECLARE
  TYPE sachs_rec IS RECORD( sach_name  sachs.sach_name%TYPE,
                                count  NUMBER);
  TYPE sachs_va IS VARRAY(5) of sachs_rec ;
  l_sachs_va  sachs_va := sachs_va();
 
BEGIN
  l_sachs_va.EXTEND(2); 
  l_sachs_va(1).sach_name := 'LAP TRINH CSHARP';
  l_sachs_va(1).count := 1;
  l_sachs_va(2).sach_name := 'CAU TRUC DU LIEU';
  l_sachs_va(2).count := 2;

  DBMS_OUTPUT.PUT_LINE( l_sachs_va(1).sach_name);
  DBMS_OUTPUT.PUT_LINE( l_sachs_va.COUNT);
   
END;
```

#### For other example, using Extend(n,m)
```sql
DECLARE
  TYPE sachs_rec IS RECORD( sach_name  sachs.sach_name%TYPE,
                                count  NUMBER);
  TYPE sachs_va IS VARRAY(5) of sachs_rec ;
  l_sachs_va  sachs_va := sachs_va();
 
BEGIN
  l_sachs_va.EXTEND(2); 
  l_sachs_va(1).sach_name := 'LAP TRINH CSHARP';
  l_sachs_va(1).count := 1;
  l_sachs_va(2).sach_name := 'CAU TRUC DU LIEU';
  l_sachs_va(2).count := 2;
  l_sachs_va.EXTEND(2,2);
  DBMS_OUTPUT.PUT_LINE( l_sachs_va(4).sach_name);
  DBMS_OUTPUT.PUT_LINE( l_sachs_va.COUNT);
   
END;
```

#### For other example, using Extend(n,m) and copy varray type.
```sql
DECLARE
  TYPE sachs_rec IS RECORD( sach_name  sachs.sach_name%TYPE,
                                count  NUMBER);
  TYPE sachs_va IS VARRAY(5) of sachs_rec ;
  l_sachs_va  sachs_va := sachs_va();
  l_copy_va   sachs_va := sachs_va();
 
BEGIN
  l_sachs_va.EXTEND(2); 
  l_sachs_va(1).sach_name := 'LAP TRINH CSHARP';
  l_sachs_va(1).count := 1;
  l_sachs_va(2).sach_name := 'CAU TRUC DU LIEU';
  l_sachs_va(2).count := 2;
  l_sachs_va.EXTEND(2,2);
  l_copy_va := l_sachs_va;
  DBMS_OUTPUT.PUT_LINE( l_copy_va(4).sach_name);
  DBMS_OUTPUT.PUT_LINE( l_copy_va.COUNT);
   
END;
```

#### For other example, using Extend(n,m) and TRIM & DELETE method.
```sql
DECLARE
  TYPE sachs_rec IS RECORD( sach_name  sachs.sach_name%TYPE,
                                count  NUMBER);
  TYPE sachs_va IS VARRAY(5) of sachs_rec ;
  l_sachs_va  sachs_va := sachs_va();
 
BEGIN
  l_sachs_va.EXTEND(2); 
  l_sachs_va(1).sach_name := 'LAP TRINH CSHARP';
  l_sachs_va(1).count := 1;
  l_sachs_va(2).sach_name := 'CAU TRUC DU LIEU';
  l_sachs_va(2).count := 2;
  l_sachs_va.EXTEND(2,2);
  l_sachs_va.TRIM;
  DBMS_OUTPUT.PUT_LINE( l_sachs_va.COUNT);
  l_sachs_va.DELETE;
  DBMS_OUTPUT.PUT_LINE( l_sachs_va.COUNT);
   
END;
```

#### For other example, using Extend in loop cursor.
```sql
DECLARE
  TYPE sachs_va IS VARRAY(5) of VARCHAR2(60) ;
  l_sachs_va      sachs_va := sachs_va();
  CURSOR cur_get_sachs IS
     SELECT *
         FROM sachs
     WHERE ROWNUM < 6;
BEGIN 
   FOR get_sachs_var IN cur_get_sachs LOOP
     l_sachs_va.EXTEND; 
     l_sachs_va(l_sachs_va.LAST) := get_sachs_var.sach_name;
   END LOOP;
   FOR i IN l_sachs_va.FIRST .. l_sachs_va.LAST LOOP
     DBMS_OUTPUT.PUT_LINE(l_sachs_va(i));
   END LOOP;
END;
```