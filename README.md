import logging

# Configuración básica para el módulo logging
# (Una alternativa más profesional a usar solo print para la depuración)
logging.basicConfig(level=logging.DEBUG, format='%(asctime)s - %(levelname)s - %(message)s')

def validar_datos(nombre, edad, correo):
    """
    Valida los datos de registro (nombre, edad, correo) y maneja excepciones.
    """
    registro_exitoso = False
    
    # Mensaje de depuración: Inicio de la validación
    print("---")
    logging.debug(f"Validando datos: Nombre='{nombre}', Edad='{edad}', Correo='{correo}'")
    print("Validando datos...")

    try:
        # 1. Verificar que el nombre sea una cadena de texto no vacía
        if not isinstance(nombre, str) or not nombre.strip():
            raise ValueError("El nombre no puede estar vacío.")

        # 2. Verificar que la edad sea un número entero mayor que cero
        # Primero se intenta convertir la entrada a entero para detectar TypeErrors y ValueErrors
        if isinstance(edad, str):
            # Intentar convertir si es una cadena (puede lanzar ValueError)
            edad_int = int(edad)
        elif isinstance(edad, (int, float)):
            # Si ya es un número (int o float), asegurarse que sea entero
            edad_int = int(edad)
        else:
            # Si no es str, int, o float, lanzar TypeError
            raise TypeError("La edad debe ser un número entero.")
        
        # Después de la conversión/verificación de tipo, validar el valor
        if edad_int <= 0:
            raise ValueError("La edad debe ser un número positivo mayor que cero.")
        
        # Ejemplo de extensión para ZeroDivisionError (solo para cumplir el requisito)
        # Podríamos simular una división interna que no tiene sentido real en el registro:
        if edad_int % 10 == 0:
             # Este es un caso de uso *artificial* para forzar un ZeroDivisionError 
             # si la edad es un múltiplo de 10, pero solo si también es 0, 
             # lo cual ya está cubierto, así que se usa una división real.
             # Mejor no forzarlo, sino dejarlo como posible error si el desarrollador divide por una variable.
             # Para el propósito del ejercicio, *simularemos* que un valor es problemático para una operación.
             # Aquí no se aplica naturalmente, así que se mantendrá el enfoque en los otros dos.
             # Sin embargo, *si el usuario entra 0 para edad*, la división 1/edad_int lo causaría.
            pass # El control <= 0 ya lo cubre.
        
        # 3. Verificar que el correo contenga un símbolo "@"
        if not isinstance(correo, str) or '@' not in correo:
            raise ValueError("El correo electrónico debe contener el símbolo '@'.")

        # Si todas las validaciones pasan
        logging.info("Validación de datos exitosa.")
        registro_exitoso = True

    except TypeError as e:
        # Captura errores de tipo, como pasar un objeto no convertible para la edad.
        print(f"Error de tipo: {e}")
        logging.error(f"Capturado TypeError: {e}")
    except ValueError as e:
        # Captura errores de valor, como edad < 0, nombre vacío o correo sin '@'.
        print(f"Error de valor: {e}")
        logging.error(f"Capturado ValueError: {e}")
    except ZeroDivisionError as e:
         # Se incluye por requisito, aunque no es natural en este contexto.
         print("Error de operación: Se intentó realizar una división por cero.")
         logging.error(f"Capturado ZeroDivisionError: {e}")
    except Exception as e:
        # Captura cualquier otra excepción no prevista
        print(f"Ocurrió un error inesperado: {e}")
        logging.critical(f"Error inesperado: {e}")
    finally:
        # Asegura que un mensaje de cierre siempre se muestre.
        if registro_exitoso:
            print("Datos registrados correctamente.")
        else:
            print("Registro finalizado (fallido).")
        print("---")
        
    return registro_exitoso

# ---
        
def probar_validaciones():
    """
    Función de prueba que llama a validar_datos con diferentes entradas.
    """
    print("== Ejecutando Pruebas de Validación ==")
    
    # Casos de prueba: (nombre, edad, correo)
    pruebas = [
        # 1. Caso Válido
        ("Ana López", 25, "ana.lopez@ejemplo.com"),
        
        # 2. Caso Inválido: TypeError (Edad no es un número)
        ("Pedro Gómez", "veinte", "pedro@ejemplo.com"),
        
        # 3. Caso Inválido: ValueError (Nombre vacío)
        ("", 30, "carlos@ejemplo.com"),
        
        # 4. Caso Inválido: ValueError (Edad <= 0)
        ("Laura Pérez", -5, "laura@ejemplo.com"),
        
        # 5. Caso Inválido: ValueError (Correo sin @)
        ("Javier Ruiz", 45, "javier.ruiz-ejemplo.com"),
        
        # 6. Caso Inválido: ValueError (Edad como string pero no convertible)
        ("Marta Mora", "cien años", "marta@ejemplo.com"),
        
        # 7. Caso Inválido: TypeError (Edad como None - forzando el TypeError)
        ("Tipo Error", None, "tipo@ejemplo.com")
    ]

    for i, (nombre, edad, correo) in enumerate(pruebas):
        print(f"\n --- Prueba {i+1} ---")
        validar_datos(nombre, edad, correo)
        
# ---

# Ejecución de la función de prueba
probar_validaciones()
