## CÚ PHÁP ĐỊNH NGHĨA MYTYPE VỚI KIỂU VARRAY
Hướng dẫn cách tạo type varray trong schema và pl/sql

### CÚ PHÁP TẠO KIỂU DỮ LIỆU (TYPE) VỚI VARRAY TRONG SCHEMA
```
CREATE OR REPLACE TYPE <TYPE_NAME> IS VARRAY(SIZE_ELEMENT) OF <ELEMENT_TYPE> [NOT NULL];
```

### LỆNH TẠO KIỂU DỮ LIỆU (TYPE) VỚI VARRAY MỖI PHẦN LÀ CHUỖI CHIỀU DÀI 100 KÝ TỰ TRONG SCHEMA
```sql
CREATE OR REPLACE TYPE mytype_va IS VARRAY(5) OF VARCHAR2(100);
```

### LỆNH TẠO TYPE VỚI ARRAY TRONG PL/SQL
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