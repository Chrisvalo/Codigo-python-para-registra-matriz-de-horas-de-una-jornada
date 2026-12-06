# Codigo-python-para-registra-matriz-de-horas-de-una-jornada
El código desarrollado en Python permite registrar los nombres de cuatro trabajadores y sus horas laboradas durante cinco días de la semana mediante una matriz. Utiliza funciones para almacenar la información, calcular el total de horas trabajadas y clasificar la jornada laboral 
def registrar_trabajadores():

    trabajadores = []

    print("===== REGISTRO DE HORAS TRABAJADAS =====")

    # Registrar 4 trabajadores
    for i in range(4):

        print("\nRegistro del trabajador", i + 1)

        nombre = input("Ingrese el nombre del trabajador: ")

        # Registrar las horas de cada dia
        lunes = float(input("Horas trabajadas el lunes: "))
        martes = float(input("Horas trabajadas el martes: "))
        miercoles = float(input("Horas trabajadas el miercoles: "))
        jueves = float(input("Horas trabajadas el jueves: "))
        viernes = float(input("Horas trabajadas el viernes: "))

        # Guardar los datos en la matriz
        trabajadores.append([
            nombre, lunes, martes, miercoles, jueves, viernes
        ])

    return trabajadores


# Funcion para calcular y clasificar las jornadas
def calcular_jornada(matriz):

    print("\n===== REPORTE DE HORAS SEMANALES =====")

    for trabajador in matriz:

        nombre = trabajador[0]

        # Sumar las horas de los cinco dias
        total = sum(trabajador[1:6])

        # Clasificar la jornada
        if total > 40:
            clasificacion = "Sobretiempo"
        else:
            clasificacion = "Horario estandar"

        # Mostrar resultados
        print("\nNombre del trabajador:", nombre)
        print("Total de horas trabajadas:", total)
        print("Clasificacion:", clasificacion)
        print("-----------------------------------")


# PROGRAMA PRINCIPAL

# Registrar los trabajadores
matriz_trabajadores = registrar_trabajadores()

# Calcular y mostrar los resultados
calcular_jornada(matriz_trabajadores)



