
# Sistema Básico de Gestión de Restaurante 
# Autor

**Nombre del estudiante:** nahomi thais jimenez araujo

**Asignatura:** Programación Orientada a Objetos

**Proyecto:** Sistema Básico de Gestión de Restaurante

# Sistema Básico de Gestión de Restaurante 

Sistema desarrollado en Python para gestionar productos y clientes de un restaurante. Aplica conceptos de Programación Orientada a Objetos, constructores, decoradores, validaciones y arquitectura modular.


#  Estructura del Proyecto
restaurante_app/
├── modelos/ 
│ ├── producto.py
│ └── cliente.py
├── servicios/ 
│ └── restaurante.py
└── main.py 



# Conceptos aplicados
 *Constructor `__init__`*: Para crear objetos con sus atributos.
 *`@property` y `@setter`*: Controlan acceso y modifican datos con validaciones.
 *`@dataclass`*: Simplifica la creación de la clase Cliente.
 *Modularidad*: Código organizado en carpetas y archivos independientes.
 # Ejecución
1. Asegúrate de tener instalado Python 3.7 o superior.
2. Abre la terminal o consola en la carpeta `restaurante_app`.
3. Ejecuta el comando:
   ```bash
   python main.py
# Reflexion 
Este sistema permite crear objetos de forma dinámica a partir de los datos ingresados por el usuario, lo que lo hace facil y útil en situaciones reales, en lugar de usar valores fijos escritos directamente en el código. El uso de validaciones y encapsulamiento garantiza que la información almacenada sea confiable y segura, reduciendo errores en su funcionamiento.