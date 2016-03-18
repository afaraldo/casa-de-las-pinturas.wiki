##Layout general

Para el layout general usamos la estructura de la plantilla [AdminLTE](https://almsaeedstudio.com/themes/AdminLTE/index.html)

Esta es una plantilla basada en bootsrap. Solo le da un estilo diferente a los estilos de bootstrap y ademas incorpora algunos componentes mas como el .box. Al hacer la vista de cada contenido usan esa estructura(pueden ver el ABM de proveedores como referencia):

```slim
section.content-header
  h1 Compras (TITULO_DE_SECCION_PRINCIPAL)
section.content
  .row
    .col-xs-12
      .box
        .box-header
          h3.box-title Listado de Proveedores (TITULO_DE_SUBSECCION)
          .box-tools.pull-right (BOTONES_DE_ACCIONES_PRINCIPALES_SI_ES_NECESARIO)
            = link_to 'Nuevo proveedor', new_proveedor_path, class: 'btn btn-primary', remote: true
        .box-body#proveedores-lista (CONTENIDO)
          = render partial: 'proveedores/list', locals: {proveedores: @proveedores}
```
      
## Componentes
En el repositorio esta la plantilla completa con su documentacion donde pueden ver como usar los componentes. En la carpeta /docs/AdminLTE/index.html

## Formularios
Usamos la gema [simple_form](https://github.com/plataformatec/simple_form) para hacer los formularios. Es bastante simple y configurable. Ya esta configurado para que use el html de bootstrap por defecto.

## Alertas
Para los mensajes principales a mostrar en la aplicacion (los que estan en la variable :flash) se pondran al comenzar el .content-wrapper.

Para mostrar mensajes que vienen por ajax se usará la libreria js [noty](http://ned.im/noty/#/about). Se usa de la siguiente forma:

```javascript
<script>
    noty({type: "error", text : "Mensaje de error"});
</script>
```

## Validaciones
Para las validaciones del lado del cliente se usará la libreria js [jquery.Validation](http://jqueryvalidation.org/)

Para usar estas validaciones vamos a usar las clases de los campos nomas. Hay un archivo en `app/assets/javascripts/libs/validationsConfig.js` donde estan definidas las clases y condiciones. Por ejemplo si queres que el campo se valide para que tenga un longitud de entre 2 y 50 le agregas la clase `textoMedio` o para que sea obligatorio `required`. Se pueden agregar mas clases con diferentes condiciones.

No hay olvidarse de inicializar el plugin haciendo: `$('#ID_DEL_FORM').validate()` despues de imprimir el formulario para que esto funcione.

## Internacionalización
Para usar los locales usados del lado del servidor del lado del cliente usamos la gema [i18n-js](https://github.com/fnando/i18n-js). En javascript se usa de la siguiente forma:

```javascript
<script>
    I18n.t("some.scoped.translation");
</script>
```

## Formateo de numeros y fechas
Para mostrar montos de monedas en las vistas:
```ruby
number_to_currency(10000) # => 10.000
```

Para mostrar cantidades en las vistas:
```ruby
number_with_precision(2000.34) # => 2.000,34
```

Para mostrar fechas:
```ruby
localize(objeto_date) # => 03/20/2016
```

Para enmascarar campos numericos en los formularios:

```javascript
NumberHelper.mascaraMoneda('.selector_de_los_inputs');
NumberHelper.mascaraCantidad('.selector_de_los_inputs');
```