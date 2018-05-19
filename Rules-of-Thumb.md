# Views
1. Use generic (class-based) views as much as possible
2. Group views of the same nature or data model together
3. Views should be named as follows: ModelName + Django representation for HTTP RESTful methods  (e.g. UserDetail, UserList, etc.)

# HTTP RESTful Methods
Format: Django - Laravel Equivalent
1. List   - Index
2. Detail - Show
3. Delete - Delete
4. Update - Update
5. Store  - Create

# Templates
1. Avoid using too much logic in templates (make if statement blocks as small as possible, avoid nested loop iterations)

# Commenting
1. Use the # for single line comments 
2. Use docstrings for longer and more comprehensive documentation 
2. Place all template files within the **project root directory folder** named "templates"
3. Name HTML template files according to their HTTP function (if possible)

# Imports
1. Avoid specific as well as wildcard imports (unless assurance of absolute usage and no duplication of imports is sure.
* Good:<br/>
`from django.views import generic`
* Bad: <br/>
`from django.views.generic import *` <br/>
or <br/>
`from django.views.generic import ListView` <br/>
`from django.views.generic import CreateView`
