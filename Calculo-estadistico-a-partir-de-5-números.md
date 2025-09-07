print("Ingrese 5 números enteros positivos (entre 1 y 1000):")
num1 = int(input("Número 1: "))
num2 = int(input("Número 2: "))
num3 = int(input("Número 3: "))
num4 = int(input("Número 4: "))
num5 = int(input("Número 5: "))
if (num1 < 1 or num1 > 1000 or
    num2 < 1 or num2 > 1000 or
    num3 < 1 or num3 > 1000 or
    num4 < 1 or num4 > 1000 or
    num5 < 1 or num5 > 1000):
    print("Error: Todos los números deben estar entre 1 y 1000.")
else:
    print("\nSeleccione una opción:")
    print("1) Promedio")
    print("2) Número mayor")
    print("3) Número menor")
    print("4) Números pares")
    print("5) Números impares")
    opcion = int(input("Opción: "))
    if opcion == 1:
        suma = num1 + num2 + num3 + num4 + num5
        promedio = suma / 5
        print("El promedio es:", promedio)
    elif opcion == 2:
        mayor = num1
        if num2 > mayor:
            mayor = num2
        if num3 > mayor:
            mayor = num3
        if num4 > mayor:
            mayor = num4
        if num5 > mayor:
            mayor = num5
        print("El número mayor es:", mayor)
    elif opcion == 3:
        menor = num1
        if num2 < menor:
            menor = num2
        if num3 < menor:
            menor = num3
        if num4 < menor:
            menor = num4
        if num5 < menor:
            menor = num5
        print("El número menor es:", menor)
    elif opcion == 4:
        print("Los números pares son:")
        if num1 % 2 == 0:
            print(f"El número {num1} es Par.")
        if num2 % 2 == 0:
            print(f"El número {num2} es Par.")
        if num3 % 2 == 0:
            print(f"El número {num3} es Par.")
        if num4 % 2 == 0:
            print(f"El número {num4} es Par.")
        if num5 % 2 == 0:
            print(f"El número {num5} es Par.")
    elif opcion == 5:
        print("Los números impares son:")
        if num1 % 2 != 0:
            print(f"El número {num1} es Impar.")
        if num2 % 2 != 0:
            print(f"El número {num2} es Impar.")
        if num3 % 2 != 0:
            print(f"El número {num3} es Impar.")
        if num4 % 2 != 0:
            print(f"El número {num4} es Impar.")
        if num5 % 2 != 0:
            print(f"El número {num5} es Impar.")
    else:
        print("Opción inválida.")

