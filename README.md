# Programa-Phyton-
Vandu Comidas – Vandu Comidas es un restaurante dedicado a ofrecer una variedad de alimentos y bebidas para satisfacer los gustos de sus clientes. Su menú cuenta con diferentes opciones, como hamburguesas, pizzas, salchipapas, perros calientes, pastas, ensaladas y bebidas naturales.
# Programa-Phyton-
Vandu Comidas – Vandu Comidas es un restaurante dedicado a ofrecer una variedad de alimentos y bebidas para satisfacer los gustos de sus clientes. Su menú cuenta con diferentes opciones, como hamburguesas, pizzas, salchipapas, perros calientes, pastas, ensaladas y bebidas naturales.

# PROBLEMA 2: PROMOCIONES DE  VANDU COMIDAS
menu = [
    ["Hamburguesa", "Comidas rapidas", 25000],
    ["Pizza", "Comidas rapidas", 30000],
    ["Ensalada", "Saludable", 18000],
    ["Pasta", "Platos fuertes", 28000],
    ["Limonada", "Bebidas", 8000],
    ["Jugo natural", "Bebidas", 12000],
    ["Perro caliente", "Comidas rapidas", 20000],
    ["Pollo a la plancha", "Platos fuertes", 35000],
    ["Salchipapa", "Comidas rapidas", 28000]
]

# Categoria objetivo y umbral de precio
categoria_objetivo = "Comidas rapidas"
umbral = 22000

# Funcion para calcular el precio final
def calcular_precio_final(producto):
    nombre = producto[0]
    categoria = producto[1]
    precio_base = producto[2]

    # Verificar si cumple las condiciones para el descuento
    if categoria == categoria_objetivo and precio_base > umbral:
        precio_final = precio_base - (precio_base * 0.15)
    else:
        precio_final = precio_base

    return precio_final


# Mostrar los resultados
print("==============================================")
print("       MENU  - PROMOCIONES")
print("==============================================")

for producto in menu:
    nombre = producto[0]
    precio_base = producto[2]

    precio_final = calcular_precio_final(producto)

    print("\nProducto:", nombre)
    print("Precio base: $", format(precio_base, ",.0f"))
    print("Precio final: $", format(precio_final, ",.0f"))

    if precio_final < precio_base:
        print("Promocion aplicada: 15% de descuento")
    else:
        print("Promocion aplicada: No")

print("\n==============================================")
print("       FIN DEL PROGRAMA")
print("==============================================")

