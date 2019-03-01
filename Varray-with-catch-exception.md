#### Sample using extend(n): bad  
```sql
DECLARE
  TYPE sachs_va IS VARRAY(2) of VARCHAR2(4);
  l_sachs_va      sachs_va ;
 
BEGIN
  l_sachs_va.EXTEND(3);
END;
```

#### Sample using extend(n): good
```sql
DECLARE
  TYPE sachs_va IS VARRAY(2) of VARCHAR2(4);
  l_sachs_va      sachs_va  := sachs_va();
 
BEGIN
  l_sachs_va.EXTEND(3);
   
EXCEPTION
  WHEN SUBSCRIPT_OUTSIDE_LIMIT THEN
    DBMS_OUTPUT.PUT_LINE(DBMS_UTILITY.FORMAT_ERROR_STACK);
    RAISE;
END;
```

#### Other sample using extend: Index should be 1.
```sql
DECLARE
  TYPE sachs_va IS TABLE of VARCHAR2(4);
  l_sachs_va      sachs_va  := sachs_va();
 
BEGIN
  l_sachs_va.EXTEND;
  l_sachs_va(0) := 'LAP TRINH C#';  --Index should be 1.
EXCEPTION
  WHEN SUBSCRIPT_OUTSIDE_LIMIT THEN
    DBMS_OUTPUT.PUT_LINE(DBMS_UTILITY.FORMAT_ERROR_STACK);
    --RAISE;
 WHEN OTHERS THEN
    DBMS_OUTPUT.PUT_LINE(DBMS_UTILITY.FORMAT_ERROR_STACK);
END;
```

#### Other sample using extend: length of varchar too small
```sql
DECLARE
  TYPE sachs_va IS VARRAY(5) of VARCHAR2(4);
  l_sachs_va      sachs_va  := sachs_va();
 
BEGIN
  l_sachs_va.EXTEND;
  l_sachs_va(1) := 'LAP TRINH C#';  --length of varchar too small
EXCEPTION
  WHEN VALUE_ERROR THEN
    DBMS_OUTPUT.PUT_LINE(DBMS_UTILITY.FORMAT_ERROR_STACK);
    RAISE;
END;
```

#### other sample using extend: exception at TRIM(2)
```sql
DECLARE
  TYPE sachs_va IS VARRAY(5) of VARCHAR2(100);
  l_sachs_va      sachs_va  := sachs_va();
 
BEGIN
  l_sachs_va.EXTEND;
  l_sachs_va(1) := 'LAP TRINH C#';
  l_sachs_va.TRIM(2); --l_sachs_va.count has 1 element. exception TRIM(2)
EXCEPTION
  WHEN VALUE_ERROR THEN
    DBMS_OUTPUT.PUT_LINE(DBMS_UTILITY.FORMAT_ERROR_STACK);
    RAISE;
END;
```
