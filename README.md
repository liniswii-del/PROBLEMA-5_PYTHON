# PROBLEMA-5_PYTHON
Proyecto Fase 5 - Fundamentos de Programación UNAD
#NOMBRE_ESTUDIANTE: Lina Paola Ramirez Piraneque
#GRUPO: 2204
#Programa: Fundamentos de Progrmación ingenieria industrial 
#Codigo Fuente: Lina Ramirez

# Programa: Control de horas trabajadas
# Fundamentos de Programacion - Fase 5
# Problema 5

# Matriz de recursos y horas trabajadas
DATOS_RECURSOS = [
    ["Ana", 8, 8, 8, 8, 8],
    ["Carlos", 9, 9, 9, 8, 8],
    ["Maria", 7, 8, 8, 8, 7],
    ["Juan", 10, 9, 9, 9, 8]
]

# Funcion para calcular y clasificar la jornada
def calcular_jornada(recurso):
    total_horas = sum(recurso[1:6])

    if total_horas > 40:
        clasificacion = "Sobretiempo"
    else:
        clasificacion = "Horario estandar"

    return total_horas, clasificacion


# Funcion principal
def mostrar_resultados():
    print("CONTROL DE HORAS SEMANALES")
    print("-" * 55)
    print("{:<12} {:<15} {:<20}".format(
        "Recurso", "Total horas", "Clasificacion"))
    print("-" * 55)

    for recurso in DATOS_RECURSOS:
        total, clasificacion = calcular_jornada(recurso)

        print("{:<12} {:<15} {:<20}".format(
            recurso[0], total, clasificacion))

    print("-" * 55)


# Ejecucion del programa
mostrar_resultados()
