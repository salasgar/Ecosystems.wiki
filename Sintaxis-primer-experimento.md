Propongo que un experimento sea un diccionario. Cada valor puede ser un número o una distribución. Nosotros nos crearemos nuestro paquete de distribuciones. 

El objetivo es que al final, si uno dice:
organism.speed = experiment_data['organisms']['category_a']['speed']()

Entonces organism.speed toma un valor según la distribución adecuada.


# Experimento 1

Nota: ¿cómo se hacen indents en la wiki?  ¿? No lo sé
{'biotope': {},
 'organisms': {'category_a' : {'category': 'Plants',
                               'number_of_organisms': fixed(10),
                               'speed': gaussian(mean=1, variance=1)}
              }
}