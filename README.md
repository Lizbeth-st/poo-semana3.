"""
Programa 2: Programación Orientada a Objetos
Archivo principal: crea objetos de la clase Mascota y ejecuta sus métodos.
"""

from mascota import Mascota


def main():
    # Creación de dos objetos (instancias) de la clase Mascota
    mascota1 = Mascota("Firulais", "Perro", 5)
    mascota2 = Mascota("Michi", "Gato", 3)

    # Se ejecutan los métodos de cada objeto
    for mascota in (mascota1, mascota2):
        mascota.mostrar_informacion()
        mascota.hacer_sonido()


# Punto de entrada del programa
if __name__ == "__main__":
    main()
