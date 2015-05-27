Normas de programación del proyecto: Estructura

ups.edu.ec.entities.Abstract (Creación de la clase de auditoria)
ups.edu.ec.entities.NOMBREMODULO (ENTIDADES)
ups.edu.ec.daos.Abstract (Creación del abstract daos)
ups.edu.ec.daos.NOMBREMODULO (OBJETOS DE ACCESO A DATOS)
ups.edu.ec.views.NOMBREMODULO (VISTAS EN JAVA FX)
ups.edu.ec.utils (CLASES UTILITARIAS DEL PROYECTO)
ups.edu.ec.mains (CLASES PRINCIPALES DE CADA MODULO ) -- NOMBREMODULOMAIN.java
ups.edu.ec.enums (ENUMERACIONES)
Nota: Utilizar en lo posible NAMEDQUERIES para consultar y con paso de parametros con nombre.

Para una mayor información sobre convenciones de programación dirigir al siguiente dirección web

JAVA
http://www.um.es/docencia/vjimenez/ficheros/practicas/ConvencionesCodigoJava.pdf

BASE DE DATOS
http://isw.siu.edu.ar/recursos/SIU-Mapuche-ConvencionesBD.doc

CODÍGO PARA GENERAR LAS SECUENCIAS EN JPA
 @SequenceGenerator(name="esquema_abreviaciontabla_seq",
                       sequenceName="esquema_abreviaciontabla_seq",
                       allocationSize=1)
    @GeneratedValue(strategy = GenerationType.SEQUENCE,
                    generator="esquema_abreviaciontabla_seq")