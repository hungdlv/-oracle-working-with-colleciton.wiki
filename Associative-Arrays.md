#### Example 1: Declare and using Associative Arrays
```sql
DECLARE
TYPE sachs_aa is table of varchar2(60) INDEX BY BINARY_INTEGER;
  l_sachs_aa  sachs_aa;
  l_sachscopy_aa sachs_aa; 
  l_empty_aa sachs_aa;
BEGIN
  l_sachs_aa(1) := 'LAP TRINH C#';
  l_sachs_aa(2) := 'ORACLE';
  l_sachs_aa(3) := 'MVC';
  DBMS_OUTPUT.PUT_LINE(' Value at index counter 2 in l_sachs_aa array '||l_sachs_aa(2));
  DBMS_OUTPUT.PUT_LINE(' Copying l_sachs_aa array to l_sachscopy_aa array');
  l_sachscopy_aa := l_sachs_aa;
  DBMS_OUTPUT.PUT_LINE(' Value at index counter 2 in l_sachscopy_aa array '||l_sachscopy_aa(2));
  DBMS_OUTPUT.PUT_LINE(' Initializing l_sachs_aa array to an empty array by assigning l_empty_aa to it');
  l_sachs_aa := l_empty_aa;
  --DBMS_OUTPUT.PUT_LINE(' Value at index counter 2 in l_sachs_aa array '||l_sachs_aa(2));
END;
```


#### Example 2: Using Cursor to asign value in Associative Arrays
```sql
DECLARE
  TYPE sachs_aa is table of sachs%ROWTYPE INDEX BY BINARY_INTEGER;
  l_sachs_aa  sachs_aa;
  counter NUMBER:=0;

  CURSOR get_sachs_cur IS
    SELECT *
      FROM sachs
      ORDER BY sach_id;
BEGIN
    FOR get_sachs_var IN get_sachs_cur LOOP
      counter := counter + 1;
      l_sachs_aa(counter).sach_id := get_sachs_var.sach_id;
      l_sachs_aa(counter).sach_name := get_sachs_var.sach_name;
      l_sachs_aa(counter).sach_value := get_sachs_var.sach_value;
    END LOOP;
    DBMS_OUTPUT.PUT_LINE('At Counter 1: sach id is '||l_sachs_aa(1).sach_id||' sach Name is '||l_sachs_aa(1).sach_name);
    DBMS_OUTPUT.PUT_LINE('At Counter 2: sach id is '||l_sachs_aa(2).sach_id||' sach Name is '||l_sachs_aa(2).sach_name);
END;
```