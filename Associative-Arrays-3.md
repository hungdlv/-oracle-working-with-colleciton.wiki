#### Example 3.1: Keyword First & Next in associative arrays 
```sql
DECLARE
   TYPE sachs_aa IS TABLE OF VARCHAR2(60) INDEX BY BINARY_INTEGER;
   l_sachs_aa  sachs_aa;
   l_index         BINARY_INTEGER;
   l_value         VARCHAR2(60);
BEGIN
   l_sachs_aa(-10) := 'c#';
   l_sachs_aa(20)  := 'oracle';
   l_sachs_aa(3)     := 'mvc';
   l_index := l_sachs_aa.FIRST;
   WHILE  l_index IS NOT NULL LOOP
      l_value := l_sachs_aa(l_index); 
      DBMS_OUTPUT.PUT_LINE('Index counter: '||l_index||' Value: '||l_value);
      L_index := l_sachs_aa.NEXT(l_index);
   END LOOP;
END;
```

#### Example 3.2: keyword First & Next in associative arrays
```sql
DECLARE
   TYPE sachs_aa IS TABLE OF NUMBER INDEX BY VARCHAR2(20);
   l_days_aa    sachs_aa;
   l_index         VARCHAR2(20);
BEGIN
   l_days_aa('c#')   := 1;
   l_days_aa('oracle') := 2;
   l_days_aa('mvc') := 3;
   l_index := l_days_aa.FIRST;
   WHILE  l_index IS NOT NULL LOOP
      DBMS_OUTPUT.PUT_LINE(l_index);
      l_index := l_days_aa.NEXT(l_index);
   END LOOP;
END;
```