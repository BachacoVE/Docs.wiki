## Desactivar las opciones de **Crear "foo"** y **Crear y Editar** de un Many2one
tomado de: http://ludwiktrammer.github.io/odoo/form-widgets-many2one-fields-options-odoo.html

**Opciones:**
-  `no_quick_create` - remueve la opción _Crear y Editar_
-  `no_create_edit` - remueve la opción _Crear "foo"_
-  `no_create` - `no_quick_create` y `no_create_edit` combinados.
-  `no_open` - en modo lectura: no lo muestra como un enlace.

**Ejemplo:**

`<field name="field_name" options="{'no_quick_create': True, 'no_create_edit': True}"/>`
