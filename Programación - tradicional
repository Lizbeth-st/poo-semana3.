"""
Programa 1: Programación Tradicional
Sistema de gestión de mascotas usando solo variables y funciones
(sin clases ni objetos).
"""


# Función que solicita por teclado los datos de la mascota
# y los devuelve como valores independientes.
def registrar_mascota():
    print("=== Registro de mascota ===")
    nombre = input("Nombre: ").strip()
    especie = input("Especie: ").strip()

    # Se valida que la edad sea un número entero no negativo
    while True:
        try:
            edad = int(input("Edad (en años): "))
            if edad >= 0:
                break
            print("La edad no puede ser negativa.")
        except ValueError:
            print("Por favor ingrese un número entero válido.")

    return nombre, especie, edad


# Función que muestra la información de la mascota de forma organizada.
def mostrar_informacion(nombre, especie, edad):
    print("\n=== Información de la mascota ===")
    print(f"Nombre : {nombre}")
    print(f"Especie: {especie}")
    print(f"Edad   : {edad} año(s)")


# Función principal: coordina el flujo del programa.
def main():
    nombre, especie, edad = registrar_mascota()
    mostrar_informacion(nombre, especie, edad)


# Punto de entrada del programa
if __name__ == "__main__":
    main()
