# Repository

## Requirements
- All requirements will be managed on GitHub Projects. Each requirement must begin with the keyword app (client) or admin to specify the development. The encharged of the requirement will be in a column next to the requirement.

## Commits
- Each commit should contain a `verb` and a `description`, choosing one of the four structures defined below.
1. Implement: used when adding a new functionality or feature that did not exist in the project. e.g. `Implement plant panel for admin`.
2. Fix: used when fixing an error or bug about views, migrations, storage, etc. e.g. `Fix data encryption in the edit form of plants`.
3. Delete: used when removing obsolete code, files, or functionalities. e.g. `Remove comments on migrations`.
4. Update: used when making changes that complement a functionality, add performance, design changes, or adjust dependencies. e.g. `Update profile pictures storage on users`.

## Git Branches
- Each member has its branch and when they see it properly, they can make a pull request to merge with development.
- The master branch will serve as production when the app is in the cloud.

## Pull requests
- The architect will accept or deny the pull requests.

# Controllers
- Each method must specify the return type, and if the method has parameters specify the data type.
- Do not echo in a method.
- Do not dd() in a method.
- Use $viewData to send content to the view.
- Use session data to send messages or alerts to the view.
- Do not define reusable logic in the controllers, if needed use utils classes.

# Models
- Define the class attributes following the example below. The primitive attributes and the non-primitive attributes must be separated with an enter.
```
    /**
     * USER ATTRIBUTES
     * $this->attributes['id'] - int - contains the user primary key (id)
     * $this->attributes['name'] - string - contains the user name
     ...
     * $this->attributes['updated_at'] - timestamp - contains the user update date
     *
     * $this-> orders - Order[] - contains the associated orders
     * $this-> reviews - Review[] - contains the associated reviews
     */
```
- The data validation must be declared in the model as a static function.
- Methods must have a return type, and if the method has parameters specify the data type.
- Do not use a setter for the id.
- Getters must be made to `created_at` and `updated_at`.
- If the model is related with other models, implement BelongsTo and HasMany functions to access the objects.

# Views

## General
- Use `blade.php` as an extension for all the views, not `html`.
- Do not open and close PHP tags in the views.
- Access to the attributes of an object through getters. e.g. `$plant->getId()`.
## Partials
- Navbar, sidebar, and footer are placed in the partials folder.
## Extends
- Every view from the folder views except those on admin, partials, and layouts folders, extends from `layouts.app`.
- Every view from admin extends from `layouts.admin`.
## Styles
- CSS styles for the admin are placed in `admin.css`.
- CSS styles for the app are placed in `app.css`.
## Lang
- Every view must implement Lang for its texts except when is information extracted from a variable/object.

# Routes
- Every route is associated with a method of a controller
- Functions are not allowed in the definition of a route
- Each route group is in a separate file