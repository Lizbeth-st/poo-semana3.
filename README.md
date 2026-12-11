"""
Módulo mascota.py
Define la clase Mascota para el enfoque de Programación Orientada a Objetos.
"""


class Mascota:
    """Representa una mascota con nombre, especie y edad (abstracción)."""

    # Constructor: inicializa los atributos del objeto
    def __init__(self, nombre, especie, edad):
        self.nombre = nombre    # Atributo: nombre de la mascota
        self.especie = especie  # Atributo: especie (perro, gato, etc.)
        self.edad = edad        # Atributo: edad en años

    # Método que muestra la información de la mascota
    def mostrar_informacion(self):
        print("\n=== Información de la mascota ===")
        print(f"Nombre : {self.nombre}")
        print(f"Especie: {self.especie}")
        print(f"Edad   : {self.edad} año(s)")

    # Método que muestra el sonido según la especie
    def hacer_sonido(self):
        sonidos = {
            "perro": "Guau guau",
            "gato": "Miau",
            "pájaro": "Pío pío",
            "pajaro": "Pío pío",
            "vaca": "Muuu",
        }
        sonido = sonidos.get(self.especie.lower(), "...(sonido desconocido)")
        print(f"{self.nombre} dice: {sonido}")
