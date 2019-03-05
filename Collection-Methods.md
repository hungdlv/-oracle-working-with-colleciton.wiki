#### Example 1: Keywords DELETE, EXISTS, LAST
```sql
DECLARE
  TYPE sachs_aa IS TABLE of VARCHAR2(60) INDEX BY BINARY_INTEGER;
  l_sachs_aa                     sachs_aa;
BEGIN
  l_sachs_aa(-10) := 'c#';
  l_sachs_aa(10)  := 'oracle';
  l_sachs_aa(20)  := 'asp';
  l_sachs_aa(25)  := 'java';
  l_sachs_aa(27)  := 'react';
  DBMS_OUTPUT.PUT_LINE('Initial count '||l_sachs_aa.COUNT||' Intial last index counter '||l_sachs_aa.LAST);
  DBMS_OUTPUT.PUT_LINE('Index counter prior to the last one is  '||l_sachs_aa.PRIOR(l_sachs_aa.LAST));
  l_sachs_aa.DELETE(20,27);
  DBMS_OUTPUT.PUT_LINE('After deleting index counters from 20 to 27 new count is '||l_sachs_aa.COUNT||' new last index counter is '||l_sachs_aa.LAST);
  IF NOT l_sachs_aa.EXISTS(25) THEN
    DBMS_OUTPUT.PUT_LINE('Index 25 does not exist');
  END IF;
  l_sachs_aa.DELETE;
  DBMS_OUTPUT.PUT_LINE('After issuing delete with no argument new count '||l_sachs_aa.COUNT||' new last index counter '||l_sachs_aa.LAST);
END;
```

#### Example 2: Iterating in collection
```sql
DECLARE
 TYPE sachs_aa IS TABLE of VARCHAR2(60) INDEX BY BINARY_INTEGER;
  l_sachs_aa                     sachs_aa;
BEGIN
  l_sachs_aa(4) := 'c#';
  l_sachs_aa(6) := 'oracle';
  l_sachs_aa(8) := 'mvc';
  FOR i IN  REVERSE l_sachs_aa.FIRST .. l_sachs_aa.LAST LOOP
    DBMS_OUTPUT.PUT_LINE('Index counter is '||i);
    IF l_sachs_aa.EXISTS(i) THEN
      DBMS_OUTPUT.put_line ('Counter '||i||' exists.Value is  '||l_sachs_aa (i));
    END IF;
  END LOOP;
END;
/
DECLARE
   TYPE sachs_aa IS TABLE OF VARCHAR2(60) INDEX BY BINARY_INTEGER;
   l_sachs_aa      sachs_aa;
   l_index         BINARY_INTEGER;
   l_value         VARCHAR2(60);
BEGIN
   l_sachs_aa(4) := 'c#';
  l_sachs_aa(6) := 'oracle';
  l_sachs_aa(8) := 'mvc';
   l_index := l_sachs_aa.FIRST;
   WHILE  l_index IS NOT NULL LOOP
      l_value := l_sachs_aa(l_index);
      DBMS_OUTPUT.PUT('Current Index is '||l_index||' Value is '||l_value);
      l_index := l_sachs_aa.NEXT(l_index);
      DBMS_OUTPUT.PUT_LINE(' Next Index is '||l_index);
   END LOOP;
END;
/
DECLARE
   TYPE sachs_aa IS TABLE OF VARCHAR2(60) INDEX BY BINARY_INTEGER;
   l_sachs_aa      sachs_aa;
   l_index         BINARY_INTEGER;
   l_value         VARCHAR2(60);
BEGIN
   l_sachs_aa(4) := 'c#';
  l_sachs_aa(6) := 'oracle';
  l_sachs_aa(8) := 'mvc';
   l_index := l_sachs_aa.LAST;
   WHILE  l_index IS NOT NULL LOOP
      l_value := l_sachs_aa(l_index);
      DBMS_OUTPUT.PUT('Current Index is '||l_index||' Value is '||l_value);
      l_index := l_sachs_aa.PRIOR(l_index);
      DBMS_OUTPUT.PUT_LINE(' Next Index is '||l_index);
   END LOOP;
END;
/

```