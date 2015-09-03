# Welcome to the django-relationships Wiki !#

## Why this version of the package ? ##
I created this version of the original [django-relationships](https://github.com/coleifer/django-relationships/tree/master) for the needs of my [Django-social](https://github.com/alexandrefrigout/Django-social) project.  
For this projects I needed to have a relationships manager but I wanted this to have the accept functionality so I extended the original package to have it.  
This package is still under development.

## New in this package ##
In the Relationship class, I added two Boolean members, accepted and rejected.  
`class Relationship(models.Model):`  
`accepted = models.BooleanField(_('Accepted'), default=False)`  
`rejected = models.BooleanField(_('Accepted'), default=False)`  
I also added the `accept`, `reject` and `get_awaiting_requests` methods.    
