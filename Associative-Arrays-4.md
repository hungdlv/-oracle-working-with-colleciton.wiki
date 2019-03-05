#### Demo using associative arrays
```sql
CREATE OR REPLACE PACKAGE globals IS
  TYPE sachs_aa IS TABLE OF NUMBER INDEX BY PLS_INTEGER;
     g_sachs_aa  sachs_aa;
     TYPE ttv_count_rec IS RECORD(sach_id NUMBER, ttv_count NUMBER);
     TYPE ttv_count_aa IS TABLE OF ttv_count_rec INDEX BY PLS_INTEGER;
END globals;
/
CREATE OR REPLACE PROCEDURE set_sachs IS
  CURSOR sachs_cur IS
  SELECT sach_id
    FROM sachs;
  l_counter NuMBER:=0;
BEGIN
  FOR sachs_var IN sachs_cur LOOP
    l_counter := l_counter + 1;
    globals.g_sachs_aa(l_counter) := sachs_var.sach_id;
  END LOOP;
  dbms_output.put_line('sachs Set count '||l_counter);
END set_sachs;
/
CREATE OR REPLACE FUNCTION get_ttv_count RETURN globals.ttv_count_aa IS
  CURSOR ttv_count_cur(p_sach_id sachs.sach_id%TYPE) IS
    SELECT count(*)
      FROM ttvs
     WHERE ttv_sach_id = p_sach_id;
  l_ttv_count_aa globals.ttv_count_aa;
  l_index NUMBER;
  l_sach_id NUMBER;
  l_counter NUMBER:=0;
BEGIN
  l_index := globals.g_sachs_aa.FIRST;
  WHILE l_index IS NOT NULL LOOP
    l_sach_id := globals.g_sachs_aa(l_index);
    l_counter := l_counter + 1;
    l_ttv_count_aa(l_counter).sach_id := l_sach_id;
    OPEN ttv_count_cur(l_sach_id);
    FETCH ttv_count_cur INTO l_ttv_count_aa(l_counter).ttv_count;
    CLOSE ttv_count_cur;
    l_index := globals.g_sachs_aa.NEXT(l_index);
  END LOOP;
  RETURN l_ttv_count_aa;
END get_ttv_count;
/
DECLARE
  l_ttv_aa globals.ttv_count_aa;
  l_index NUMBER:= 0;
BEGIN
  -- Populate globals.g_sachs_aa
  set_sachs;
  l_ttv_aa := get_ttv_count;
  l_index := l_ttv_aa.FIRST;
  DBMS_OUTPUT.PUT_LINE('COUNT '|| l_ttv_aa.count);
  WHILE l_index IS NOT NULL LOOP
    DBMS_OUTPUT.PUT_LINE('sach Id: '||l_ttv_aa(l_index).sach_id||' ttv Count '||l_ttv_aa(l_index).ttv_count);
    l_index := l_ttv_aa.NEXT(l_index);
  END LOOP;
END;
/
  
```