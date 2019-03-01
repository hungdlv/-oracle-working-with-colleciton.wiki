#### Example Multilevel: Associative with in associative

```sql
DECLARE    
  TYPE sachs_aa IS TABLE OF VARCHAR2(60) INDEX BY BINARY_INTEGER;
  TYPE mss_rec IS RECORD(ms_id NUMBER, sachs sachs_aa);
  TYPE mss_aa IS TABLE OF mss_rec INDEX BY BINARY_INTEGER;
  l_sachs_aa  sachs_aa;
  l_mss_aa mss_aa;
BEGIN
  l_sachs_aa(1)           := 'LAP TRINH C#';
  l_sachs_aa(2)           := 'SQL SERVER';
  l_mss_aa(1).ms_id := 1;
  l_mss_aa(1).sachs    := l_sachs_aa;
  l_sachs_aa(1)           := 'CAU TRUC DU LIEU';
  l_sachs_aa(2)           := 'LAP TRINH PLSQL';
  l_mss_aa(2).ms_id := 2;
  l_mss_aa(2).sachs    := l_sachs_aa;

--Access element
  DBMS_OUTPUT.PUT_LINE(l_mss_aa(1).sachs(2));
  
  --Replace element 
  l_mss_aa(1).sachs(2):= 'SQL SERVER 12';
  DBMS_OUTPUT.PUT_LINE(l_mss_aa(1).sachs(2));
  
  --Add a sach
  l_mss_aa(2).sachs(3):= 'NODEJS';
  DBMS_OUTPUT.PUT_LINE('Count is '|| l_mss_aa(2).sachs.COUNT);
  
  --Remove the sach
  l_mss_aa(2).sachs.DELETE(2);   
  DBMS_OUTPUT.PUT_LINE('Count is '|| l_mss_aa(2).sachs.COUNT);
END;

```