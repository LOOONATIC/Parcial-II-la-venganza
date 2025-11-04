# 🧾 Proyecto 2 – Sistema de Facturación Agrícola

**Programación Orientada a Objetos (Herencia y Relaciones)**
**Universidad Tecnológica de Pereira**
**Docente:** Alejandro Rodas Vásquez

---

## 📘 Descripción General

Este proyecto implementa un **sistema de facturación para una tienda agrícola**, aplicando los principios de **programación orientada a objetos**, **herencia**, **relaciones entre clases** y **modularidad**.

El objetivo es modelar una tienda que vende productos agrícolas (fertilizantes, controles de plagas y antibióticos) y gestionar las facturas generadas por los clientes.

---

## ⚙️ Requerimientos Funcionales

El sistema debe permitir:

1. **Registrar clientes** con nombre y cédula.
2. **Registrar productos** agrícolas de dos tipos:

   * **Productos de Control**

     * Atributos: registro ICA, nombre, frecuencia de aplicación y valor.
     * Subtipos:

       * **Control de Plagas** (tiene periodo de carencia).
       * **Control de Fertilizantes** (tiene fecha de última aplicación).
   * **Antibióticos**

     * Atributos: nombre, dosis, tipo de animal (bovinos, caprinos o porcinos) y precio.
3. **Registrar facturas (pedidos)** asociadas a un cliente.

   * Cada factura contiene fecha y valor total.
   * Una factura puede incluir múltiples productos.
4. **Consultar facturas por cédula del cliente** mediante la función `buscar_por_cedula()`.

   * Debe mostrar todas las facturas y productos comprados por el cliente.

---

## 🧩 Requerimientos de Arquitectura de Software

El proyecto debe seguir una **arquitectura modular por capas**:

### Estructura recomendada:

```
Proyecto_Facturacion/
│
├── modelo/
│   ├── cliente.py
│   ├── producto.py
│   ├── control.py
│   ├── controlPlagas.py
│   ├── controlFertilizantes.py
│   ├── antibiotico.py
│   ├── factura.py
│
├── crud/
│   ├── clienteCrud.py
│   ├── facturaCrud.py
│
├── test/
│   ├── test_cliente.py
│   ├── test_factura.py
│   ├── test_relaciones.py
│
├── ui/
│   ├── main.py
│
├── README.md
└── requirements.txt
```

Cada clase debe estar en un **archivo separado** dentro del componente `modelo`.
El sistema debe emplear **namespaces o módulos** para separar responsabilidades entre las capas `Modelo`, `CRUD`, `UI` y `Test`.

---

## 🧪 Pruebas y Evidencias

Se deben entregar las siguientes evidencias:

* ✅ **Pruebas unitarias** ejecutadas correctamente.
* 🪲 **Pantallazos del debug**, mostrando la composición de objetos (por ejemplo, un cliente con varias facturas).
* 📊 **Diagrama de Clases** que muestre las relaciones de herencia y asociación.
* 🧱 **Diagrama de Componentes** representando la arquitectura modular.

---

## 🧠 Conceptos Clave Aplicados

* **Herencia:**

  * `ControlDePlagas` y `ControlDeFertilizantes` heredan de `ProductoDeControl`.
* **Relaciones (Composición/Agregación):**

  * Un `Cliente` tiene muchas `Facturas`.
  * Una `Factura` contiene varios `Productos`.
* **Modularidad:**

  * Separación clara entre modelo de datos, lógica de negocio y presentación.

---

## 🚀 Ejecución

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/usuario/Proyecto_Facturacion.git
   cd Proyecto_Facturacion
   ```
2. Ejecutar el programa principal:

   ```bash
   python ui/main.py
   ```
3. Ejecutar las pruebas unitarias:

   ```bash
   pytest test/
   ```

---

## 🧾 Autores

* **Nombre de los estudiantes:**
  *(Escribir aquí los nombres de la pareja del proyecto)*

---

¿Quieres que te genere también una **versión en formato Markdown lista para GitHub** (`README.md`) con formato visual (emoji, secciones colapsables y resaltado de código)? Así quedaría con buen estilo para subir directamente.
