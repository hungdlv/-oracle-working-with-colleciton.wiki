#### Example 3: Declare and assign value
```sql
DECLARE
TYPE sachs_aa is table of varchar2(60) INDEX BY BINARY_INTEGER;
  l_sachs_aa  sachs_aa;
BEGIN
  l_sachs_aa(-10) := 'c#';
  l_sachs_aa(20) := 'oracle';
  DBMS_OUTPUT.PUT_LINE(' Value at index counter 20 in l_sachs_aa array initially '||l_sachs_aa(20));
  l_sachs_aa(3) := 'sample';
  l_sachs_aa(20) := 'data';
  DBMS_OUTPUT.PUT_LINE(' New Value at index counter 20 in l_sachs_aa array is '||l_sachs_aa(20));
END;
```

#### Example 4: Cases throw exception
```sql
DECLARE
  TYPE sachs_aa IS TABLE of VARCHAR2(4) NOT NULL INDEX BY BINARY_INTEGER;
  l_sachs_aa       sachs_aa;
BEGIN
  l_sachs_aa(1) := NULL;
END;
/
DECLARE
  TYPE sachs_aa IS TABLE of VARCHAR2(4) NOT NULL INDEX BY BINARY_INTEGER;
  l_sachs_aa       sachs_aa;
BEGIN
  l_sachs_aa(1) := 'c#';
END;
/
DECLARE
  TYPE sachs_aa IS TABLE of VARCHAR2(10) NOT NULL INDEX BY BINARY_INTEGER;
  l_sachs_aa       sachs_aa;
BEGIN
  l_sachs_aa(1) := 'c#';
 dbms_output.put_line(l_sachs_aa(2));
END;
/

```