# 📦 Proyecto SEMEDICAL – Sistema de Pedidos CEDI

## 🧩 Descripción
Este proyecto implementa una **solución mínima viable (MVP)** para la gestión de pedidos entre la **Farmacia Principal** y el **Centro de Distribución (CEDI)**.  
Su objetivo es digitalizar el proceso de solicitud y confirmación de productos, eliminando el uso de medios informales como llamadas o mensajes de WhatsApp y garantizando **trazabilidad**, **eficiencia** y **reducción de errores**.

---

## ✨ Características principales
- Consulta en tiempo real del inventario disponible en el CEDI.  
- Registro de pedidos desde la Farmacia Principal.  
- Confirmación y seguimiento del pedido desde la interfaz del CEDI.  
- Control de estado: *Pendiente*, *Solicitud 1ra*, *Agendado*.  
- Identificación del paciente atendido.  
- Actualización automática del estado del pedido.  
- Interfaces desarrolladas con **HTML, CSS (Bootstrap)** y **JavaScript**.

---

## 🏗️ Arquitectura del sistema
El sistema se basa en una arquitectura **cliente-servidor** con las siguientes capas:

1. **Frontend (Interfaz de usuario):**
   - HTML, CSS (Bootstrap), JavaScript.
   - Páginas: `interfaz_farmacia_principal.html` y `interfaz_cedi.html`.

2. **Backend (API / Lógica de negocio):**
   - Puede implementarse en Python (Flask/Quart), Node.js o .NET según el entorno.
   - Conexión a base de datos SQL Server o MySQL.

3. **Base de Datos:**
   - Tablas principales: `Saldos` y `PedidosCedi`.
   - Cada pedido contiene: ID autogenerado, producto, cantidad, estado, paciente, timestamps y auxiliar responsable.

---

## ⚙️ Fases de Desarrollo
1. **Análisis y levantamiento de requerimientos.**  
2. **Diseño del modelo de base de datos.**  
3. **Diseño de interfaces (prototipo HTML/CSS).**  
4. **Implementación del flujo de pedidos.**  
5. **Integración con base de datos y pruebas.**  
6. **Documentación y despliegue.**

---

## 💻 Requisitos del sistema

### 7.1 Dependencias principales
- Navegador web moderno (Edge, Chrome, Firefox).  
- Servidor local o web (opcional).  
- MySQL o SQL Server para pruebas.

### 7.2 Dependencias de desarrollo
- [Bootstrap 5.3.3](https://getbootstrap.com)  
- [Node.js](https://nodejs.org) o [Python 3.10+](https://www.python.org) (opcional para backend)  

---

## 🧠 Uso
1. Abrir `interfaz_farmacia_principal.html` para registrar pedidos.  
2. Buscar productos disponibles en el CEDI.  
3. Seleccionar los productos y confirmar el pedido.  
4. El pedido será visible en `interfaz_cedi.html` donde se podrá confirmar la recepción y despacho.

---

## ⚙️ Configuración
- Coloca los archivos HTML en el mismo directorio junto a los recursos (`favicon.png`, `semedical_logo.png`).  
- Configura la conexión de base de datos en el backend si aplica.  
- Personaliza colores o estilos dentro de la etiqueta `<style>` en el HTML.  

---

## 🧪 Testing
- Pruebas manuales en el navegador.  
- Validar búsqueda, selección, confirmación y mensajes de éxito.  
- Simular interacción entre farmacia y CEDI.  

---

## 🔒 Seguridad
- Validación de campos antes de registrar un pedido.  
- Restricción de acceso según rol (Farmacia o CEDI).  
- Registro de auditoría con fecha y usuario.  

---

## 👨‍💻 Desarrollador

### Estructura del proyecto

```bash
/pedidos-cedi
│
│── interfaz_farmacia_principal.html
│── interfaz_cedi.html
│── favicon.png
│── semedical_logo.png
│── README.md
```

### Contribuir
1. Fork el proyecto
2. Crear rama feature (`git checkout -b feature/nueva-caracteristica`)
3. Commit cambios (`git commit -m 'Agregar nueva característica'`)
4. Push a la rama (`git push origin feature/nueva-caracteristica`)
5. Crear Pull Request

## Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo [LICENSE](LICENSE) para más detalles.

## Autor

**Manuel Caro**

## Soporte Técnico

Para soporte técnico o consultas sobre la implementación, contactar al equipo de desarrollo de Semedical S.A.S.
