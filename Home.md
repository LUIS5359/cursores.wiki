# Ejercicio 1: Ajustar Saldos Uno a Uno  

```sql
CREATE PROCEDURE AjustarSaldosUnoAUno
AS
BEGIN
    DECLARE @IDNeg INT, @SaldoNeg DECIMAL(10,2);
    DECLARE @IDPos INT, @SaldoPos DECIMAL(10,2);

    DECLARE cursor_negativos CURSOR FOR
    SELECT ID, Saldo FROM Cuentas WHERE Saldo < 0 ORDER BY Saldo ASC; 
    
    OPEN cursor_negativos;
    FETCH NEXT FROM cursor_negativos INTO @IDNeg, @SaldoNeg;

    WHILE @@FETCH_STATUS = 0
    BEGIN
        WHILE @SaldoNeg < 0
        BEGIN
            DECLARE cursor_positivos CURSOR FOR
            SELECT ID, Saldo FROM Cuentas WHERE Saldo > 0 ORDER BY Saldo ASC;
            
            OPEN cursor_positivos;
            FETCH NEXT FROM cursor_positivos INTO @IDPos, @SaldoPos;

            WHILE @@FETCH_STATUS = 0 AND @SaldoNeg < 0
            BEGIN
                IF @SaldoPos > 0
                BEGIN
                    UPDATE Cuentas SET Saldo = Saldo - 1 WHERE ID = @IDPos;
                    UPDATE Cuentas SET Saldo = Saldo + 1 WHERE ID = @IDNeg;
                    
                    SET @SaldoNeg = @SaldoNeg + 1;
                    SET @SaldoPos = @SaldoPos - 1;
                END
                
                FETCH NEXT FROM cursor_positivos INTO @IDPos, @SaldoPos;
            END

            CLOSE cursor_positivos;
            DEALLOCATE cursor_positivos;
          
        END

        FETCH NEXT FROM cursor_negativos INTO @IDNeg, @SaldoNeg;
    END
    
    CLOSE cursor_negativos;
    DEALLOCATE cursor_negativos;
END;
```

```sql
EXEC AjustarSaldosUnoAUno;

SELECT * FROM Cuentas;
```

```sql
UPDATE Cuentas SET Saldo = -100 WHERE ID = 1;
UPDATE Cuentas SET Saldo = 500 WHERE ID = 2;
UPDATE Cuentas SET Saldo = 300 WHERE ID = 3;
UPDATE Cuentas SET Saldo = 200 WHERE ID = 6;
```

---

# Ejercicio 2: Registro de Deudores  

```sql
CREATE TABLE Deudores (
    ID INT PRIMARY KEY IDENTITY(1,1),
    ID_Cuenta INT UNIQUE,
    SaldoNegativo DECIMAL(10,2),
    FechaRegistro DATETIME DEFAULT GETDATE()
);
```

```sql
CREATE PROCEDURE addDeudores
AS
BEGIN
    DECLARE @ID_Cuenta INT, @Saldo DECIMAL(10,2);

    DECLARE cursor_negativos CURSOR FOR
    SELECT ID, Saldo FROM Cuentas WHERE Saldo < 0;

    OPEN cursor_negativos;
    FETCH NEXT FROM cursor_negativos INTO @ID_Cuenta, @Saldo;

    WHILE @@FETCH_STATUS = 0
    BEGIN
        IF NOT EXISTS (SELECT 1 FROM Deudores WHERE ID_Cuenta = @ID_Cuenta)
        BEGIN
            INSERT INTO Deudores (ID_Cuenta, SaldoNegativo)
            VALUES (@ID_Cuenta, @Saldo);
        END
        ELSE
        BEGIN
            UPDATE Deudores SET SaldoNegativo = @Saldo WHERE ID_Cuenta = @ID_Cuenta;
        END

        FETCH NEXT FROM cursor_negativos INTO @ID_Cuenta, @Saldo;
    END

    CLOSE cursor_negativos;
    DEALLOCATE cursor_negativos;

    DECLARE cursor_pagadas CURSOR FOR
    SELECT ID_Cuenta FROM Deudores
    WHERE ID_Cuenta NOT IN (SELECT ID FROM Cuentas WHERE Saldo < 0);

    OPEN cursor_pagadas;
    FETCH NEXT FROM cursor_pagadas INTO @ID_Cuenta;

    WHILE @@FETCH_STATUS = 0
    BEGIN
        DELETE FROM Deudores WHERE ID_Cuenta = @ID_Cuenta;
        FETCH NEXT FROM cursor_pagadas INTO @ID_Cuenta;
    END

    CLOSE cursor_pagadas;
    DEALLOCATE cursor_pagadas;
END;
```

```sql
EXEC addDeudores;
SELECT * FROM Deudores;
```

```sql
DROP PROCEDURE addDeudores;
```