#### Init DB
```sql
CREATE OR REPLACE TYPE sachs_va AS VARRAY(5) OF VARCHAR2(100);
/
CREATE TYPE mss_ot AS OBJECT (ms_id NUMBER, ms_sach_id NUMBER);
/
CREATE OR REPLACE TYPE  mss_va IS VARRAY(5) OF mss_ot;
/
CREATE TABLE ttv_mss (
   ttv_id NUMBER,
   ttv_month VARCHAR2(8),
   sachslist      sachs_va    DEFAULT sachs_va(),
   msslist    mss_va  DEFAULT mss_va());
/
```

#### Insert a record into "ttv_mss" table  
```sql
DECLARE
   l_sachs_va      sachs_va := sachs_va();
   l_mss_va     mss_va:= mss_va();
   l_mss_ot     mss_ot := mss_ot(1,1);
 
BEGIN
   l_sachs_va.EXTEND(2); 
   l_sachs_va(1) := 'LAP TRINH C#'; 
   l_sachs_va(2) := 'TRIET HOC MAC-LENIN';

   l_mss_va.EXTEND(2);
   l_mss_va(1) := l_mss_ot;
   l_mss_va(2) := mss_ot(2,2);
   INSERT INTO  ttv_mss  (ttv_id, ttv_month,  sachslist,   msslist)  
                    VALUES  (  1,    'JANUARY',  l_sachs_va,  l_mss_va);
   COMMIT;
END;
```

#### Check a value inserted  
```sql
select * from ttv_mss;
```

#### Update a record 
```sql
DECLARE
   l_sachs_va      sachs_va := sachs_va();
   l_mss_va    mss_va:= mss_va();
   l_mss_ot    mss_ot := mss_ot(1,1);
 
BEGIN
   l_sachs_va.EXTEND(1); 
   l_sachs_va(1) := 'sql server';

   l_mss_va.EXTEND(2);
   l_mss_va(1) := l_mss_ot;
   l_mss_va(2) := mss_ot(3,3);
   UPDATE ttv_mss SET sachslist = l_sachs_va,
                         msslist = l_mss_va
                  WHERE  ttv_id = 1
                    AND  ttv_month =  'JANUARY';
   COMMIT;
END;
```

#### Recheck data
```sql
select * from ttv_mss;
```

#### Clear data
```sql
BEGIN
   DELETE FROM ttv_mss ;
   COMMIT;
END;
```

#### Other sample: insert a record into ttv_mss
```sql
INSERT INTO  
   ttv_mss (ttv_id, 
               ttv_month,
               sachslist,     
               msslist)  
      VALUES ( 1, 
               'JANUARY',     
               sachs_va('LAP TRINH C#', 'LAP TRINH C++'),  
               mss_va(mss_ot(1,1),mss_ot(2,2)));
COMMIT;
```

#### Using TABLE keyword to select columns
```sql
SELECT  ms_id, 
        ms_sach_id 
  FROM  TABLE(SELECT msslist FROM  ttv_mss
                               WHERE  ttv_id = 1  
                                 AND  ttv_month =  'JANUARY'); 
SELECT  b.COLUMN_VALUE 
  FROM  ttv_mss a, 
        TABLE(sachslist) b
 WHERE  ttv_id = 1  
   AND  ttv_month =  'JANUARY'; 
```