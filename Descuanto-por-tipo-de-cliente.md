print("¿Qué tipo de cliente es usted?")
print("1) Nuevo")
print("2) Regular")
print("3) VIP")
tipo_cliente = int(input("Seleccione el tipo de cliente (1, 2 o 3): "))
precio_original = float(input("Ingrese el precio original del producto: "))
if precio_original <= 0:
    print("Error: El precio debe ser mayor que 0.")
    exit()

cantidad = int(input("Seleccione la cantidad de productos a comprar: "))

descuento = 1
descuento2 = 1

if cantidad >= 5 and cantidad <= 9:
    descuento = 0.90
elif cantidad >= 10 and cantidad <= 19:
    descuento = 0.85
elif cantidad >= 20:
    descuento = 0.80

if tipo_cliente == 3:      
    descuento2 = 0.80
elif tipo_cliente == 2:    
    descuento2 = 0.90
elif tipo_cliente == 1:    
    descuento2 = 1

semitotal = precio_original * cantidad
total_descuento = semitotal * descuento
total = total_descuento * descuento2
precio_articulo = precio_original * descuento * descuento2

print("\n--- Detalle de la compra ---")
print("Precio antes de descuento: ", round(semitotal, 2))
print("Precio del artículo individual: ", round(precio_original, 2))
print("Cantidad de productos:", cantidad)
print("Descuento por cantidad:", descuento, "por pieza")
print("Descuento por tipo de cliente:", descuento2, "por pieza")
print("Precio por pieza con descuentos: ", round(precio_articulo, 2))
print("Total a pagar: ", round(total, 2))
