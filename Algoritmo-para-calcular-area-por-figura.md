import math

print("Elija la figura de la cual requiere el área")
print("1) Triángulo")
print("2) Círculo")
print("3) Rectángulo")
print("4) Cuadrado")

figura = int(input("Ingrese el número de la figura: "))

if figura <= 0 or figura >= 5:
    print("Error, elija una figura existente.")
else:
    if figura == 1:
        basetriangulo = float(input("Escriba la base: "))
        alturatriangulo = float(input("Escriba la altura: "))
        semitotaltriangulo = basetriangulo * alturatriangulo
        areatriangulo = semitotaltriangulo/2
        print("El área del triángulo es:", areatriangulo)

    elif figura == 2:
        radio = float(input("Escriba el radio del círculo: "))
        areacirculo = math.pi*(radio**2)
        print("El área del círculo es:", areacirculo)

    elif figura == 3:
        baserectangulo = float(input("Escriba la base del rectángulo: "))
        alturarectangulo = float(input("Escribe la altura del rectángulo: "))
        arearectangulo = baserectangulo*alturarectangulo
        print("El área del rectángulo es:", arearectangulo)

    elif figura == 4:
        lado = float(input("Escriba el largo de un lado del cuadrado: "))
        areacuadrado = lado*lado
        print("El área del cuadrado es:", areacuadrado)
