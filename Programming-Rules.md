# Programming Rules

## 1. General rules

1. The entire project must follow the MVC architecture.  
2. All code in the project must be written in English.  
3. Each file must include at the top (line 1) a comment with the name of the author of the code.  
4. DRY principles must be applied and unnecessary duplication must be avoided.  
5. Every change must respect these rules, as well as the [Style Guide](Style-Guide), before being pushed to the repository.  


## 2. Naming conventions

1. Classes must be named using PascalCase. Example: ProductController.  
2. Methods and variables must be named using camelCase. Example: $viewData, getFormattedDate().  
3. Database columns must be named using snake_case. Example: created_at, category_id.  
4. Route names must follow the entity.action format. Example: product.index, product.show.  
5. Controllers must have the same name as the model they represent, which in turn corresponds to the domain entity.  
   Example: Entity Product → Model Product → Controller ProductController.  


## 3. Route rules

1. Routes must only invoke controllers.  
2. Logic inside routes is not allowed.  
3. Do not repeat the HTTP verb in the URL.  
4. Use string-based reference.  


## 4. Controller rules

1. All methods must have parameter and return types.  
2. All data sent to the view must be stored in $viewData.  
3. The use of dd() is not allowed.  
4. Do not perform validations directly in the controller.  
5. Each controller must have a single responsibility.  
6. Import classes using use at the top.  


## 5. Model rules

1. All models must define $fillable.  
2. Getters and setters must be implemented for attributes.  
3. Do not create setters for id or timestamps.  
4. Data transformation logic must be placed in the model.  
5. Every model must include a comment block describing its attributes, including name, type, and purpose of each one.  


## 6. Relationship rules

1. Each association defined in the class diagram must be translated into two functions in the corresponding models, one for each side of the relationship, following Eloquent conventions (Example: belongsTo, hasMany, hasOne, belongsToMany).  
2. Eager loading must be used when necessary.  
3. Relationships must be accessed through methods (getters).  


## 7. View rules

1. All views must use Blade.  
2. All views must extend a base layout.  
3. Pure PHP is not allowed in views.  
4. Complex logic must not be included in views.  
5. Hardcoded text is not allowed; all text must be managed using Laravel’s lang/ system.  
6. Data must be accessed through getters.  
7. Do not import classes within views.  
8. Do not duplicate CSS.  


## 8. Dependency rules

1. Controllers must depend on interfaces when applicable.  
2. Implementations must be registered in a Service Provider.  


## 9. Using repository branches.
- The `main` branch represents the stable version of the project and should not be used for direct development. 
- The `develop` branch is used to integrate the system’s shared foundation, global architectural adjustments, general configuration, common layouts, conventions, technical documentation, and changes that affect the entire team. 
- The `feature/*` branches are used to implement specific, isolated features of the project. In this repository, `feature/catalog` is used for everything related to the catalog and product display; `feature/cart-orders` for the shopping cart and order flow; and `feature/admin-panel` for features exclusive to the admin panel. All development must first be carried out on the corresponding branch and then integrated via a pull request before being merged into main.


## 10. Commit Message Conventions.

1. The feat prefix must be used when implementing a new functionality. Example: feat: implement product catalog.
2. The fix prefix must be used when correcting errors in the system. Example: fix: correct cart total calculation.
3. The refactor prefix must be used for internal improvements without changing functionality. Example: refactor: simplify order validation logic.
4. The style prefix must be used for formatting or visual changes without affecting logic. Example: style: format controller code.
5. The docs prefix must be used for documentation changes only. Example: docs: update README with setup instructions.
6. The chore prefix must be used for setup, configuration, or generated files without business logic. Example: chore: create base models and migrations.
