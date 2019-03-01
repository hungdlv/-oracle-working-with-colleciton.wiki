#### Create objects in schema
```sql
CREATE OR REPLACE TYPE sachs_nt IS TABLE OF VARCHAR2(60);
/
CREATE OR REPLACE TYPE ttvs_ot IS OBJECT(ttv_id NUMBER, sachs sachs_nt);
/
CREATE OR REPLACE TYPE  ttvs_nt IS TABLE OF ttvs_ot;
/
```

#### Sample Nested with nested in PL/SQL block:
```sql
DECLARE
  l_sachs_nt sachs_nt := sachs_nt();
  l_ttvs_nt ttvs_nt := ttvs_nt();
BEGIN
  l_sachs_nt.EXTEND(2);
  l_sachs_nt(1) := 'sql server';
  l_sachs_nt(2) := 'c#';
  l_ttvs_nt.EXTEND;
  l_ttvs_nt(1) := ttvs_ot(1,l_sachs_nt);
  l_ttvs_nt.EXTEND;
  l_ttvs_nt(2) := ttvs_ot(2,sachs_nt('oracle','triet hoc'));
  
  --Access element
  DBMS_OUTPUT.PUT_LINE(l_ttvs_nt(1).sachs(2));
  
  --Replace element
  l_ttvs_nt(1).sachs(2):= 'sql server 12';  
  DBMS_OUTPUT.PUT_LINE(l_ttvs_nt(1).sachs(2));
  
  --Add a third
  l_ttvs_nt(2).sachs.EXTEND;
  l_ttvs_nt(2).sachs(3):= 'nodejs';
  DBMS_OUTPUT.PUT_LINE(l_ttvs_nt(2).sachs.COUNT);
  
  --Remove
  l_ttvs_nt(2).sachs.DELETE(2);   
  DBMS_OUTPUT.PUT_LINE('Count is '|| l_ttvs_nt(2).sachs.COUNT);
END;
/
```

#### Create table has nested within nested:
```sql
CREATE TABLE monthly_ttvs
    (act_id NUMBER,
     act_month VARCHAR2(8),
     ttv_info  ttvs_nt)
  NESTED TABLE ttv_info STORE AS ttv_store
    (NESTED TABLE sachs STORE AS sachs_store);
```

#### Insert into table has nested:
```sql
INSERT INTO monthly_ttvs
    (act_id,
     act_month,
     ttv_info )
    VALUES
    (1,
      'JANUARY',
      ttvs_nt( 
          ttvs_ot(1, sachs_nt('sql', 'oracle') ) ,
          ttvs_ot(2, sachs_nt('nodejs')  ) 
       )  
    );
/
```

#### Using cursor to fetch data in table nested:
```sql
 DECLARE
   CURSOR ttv_info_cur IS
       SELECT act_id,
                        ttv_info 
           FROM monthly_ttvs
           WHERE act_month = 'JANUARY';
   l_act_id monthly_ttvs.act_id%TYPE;
   l_ttv_info ttvs_nt;
   l_sachs_nt sachs_nt;
BEGIN
   OPEN ttv_info_cur;
    FETCH ttv_info_cur 
       INTO l_act_id,
                   l_ttv_info;
     CLOSE ttv_info_cur;
   FOR i IN l_ttv_info.FIRST .. l_ttv_info.LAST LOOP
     DBMS_OUTPUT.PUT_LINE('ttv id: '||l_ttv_info(i).ttv_id);
     l_sachs_nt :=l_ttv_info(i).sachs;
     FOR j IN l_sachs_nt.FIRST ..l_sachs_nt.LAST LOOP
       DBMS_OUTPUT.PUT_LINE('Placed ttv for sach id : '||l_sachs_nt(j));
     END LOOP;
   END LOOP;
END;
/
```


   
