# Reglas de Programación

## 1. Reglas generales

1. Todo el proyecto debe seguir la arquitectura MVC.
2. Todo el código del proyecto debe estar en inglés.
3. Cada archivo debe incluir en la parte superior (línea 1) un comentario con el nombre del autor del código.
4. Se deben aplicar principios DRY y evitar duplicación innecesaria.
5. Todo cambio debe respetar estas reglas, así como [la guía de estilo](Guía-de-Estilo), antes de subirse al repositorio.



## 2. Convenciones de nombres

1. Las clases deben nombrarse en PascalCase.  
   Ejemplo: ProductController.

2. Los métodos y variables deben nombrarse en camelCase.  
   Ejemplo: $viewData, getFormattedDate().

3. Las columnas de base de datos deben nombrarse en snake_case.  
   Ejemplo: created_at, category_id.

4. Los nombres de rutas deben seguir el formato entidad.accion.  
   Ejemplo: product.index, product.show.

5. Los controladores deben tener el mismo nombre del modelo que representan, el cual a su vez corresponde a la entidad del dominio.  
   Ejemplo: Entidad Product → Modelo Product → Controlador ProductController.


## 3. Reglas para rutas

1. Las rutas solo deben invocar controladores.
2. No se permite lógica dentro de las rutas.
3. No repetir el verbo HTTP en la URL.
4. Usar String-based reference


## 4. Reglas para controladores

1. Todos los métodos deben tener tipo de parámetro y retorno.
2. Toda la información enviada a la vista debe ir en $viewData.
3. No se permite usar dd().
4. No hacer validaciones directamente en el controlador.
5. Cada controlador debe tener una sola responsabilidad.
6. Importar clases con use en la parte superior.


## 5. Reglas para modelos

1. Todos los modelos deben definir $fillable.
2. Se deben implementar getters y setters para los atributos.
3. No se debe crear setter para el id ni para los timestamps.
4. La lógica de transformación de datos debe ir en el modelo.
5. Todo modelo debe incluir un bloque de comentarios que describa sus atributos, indicando nombre, tipo y propósito de cada uno.


## 6. Reglas para relaciones

1. Cada asociación definida en el diagrama de clases debe traducirse en dos funciones dentro de los modelos correspondientes, una por cada extremo de la relación, siguiendo las convenciones de Eloquent (Ejemplo: belongsTo, hasMany, hasOne, belongsToMany)
2. Se debe usar eager loading cuando sea necesario.
3. Las relaciones deben accederse mediante métodos (getters).


## 7. Reglas para vistas

1. Todas las vistas deben usar Blade.
2. Todas las vistas deben extender un layout base.
3. No se permite PHP puro en las vistas.
4. No se debe incluir lógica compleja en las vistas.
5. No se deben usar textos quemados; todos los textos deben gestionarse mediante el sistema lang/ de Laravel.
6. Los datos deben accederse mediante getters.
7. No importar clases dentro de las vistas.
8. No duplicar CSS.


## 8. Reglas de dependencias

1. Los controladores deben depender de interfaces cuando aplique.
2. Las implementaciones deben registrarse en un Service Provider.

