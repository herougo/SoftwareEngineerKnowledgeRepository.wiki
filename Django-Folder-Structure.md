## Simple TechWithTim Example (Not Preferred)

https://github.com/techwithtim/Music-Controller-Web-App-Tutorial/

- music_controller
  - wsgi.py
- spotify
- frontend
- api

## HackSoftware (Not Preferred?)

https://github.com/HackSoftware/Django-Styleguide-Example/

- config
    - wsgi.py
- styleguide_example
  - (apps)
- manage.py
- ...

## James Beith (More Preferred)

https://www.jamesbeith.co.uk/blog/how-to-structure-django-projects/

- src/
    - crema/
        - data/
            - migrations/
            - models/
        - domain/
            - baskets/
            - orders/
            - products/
            - users/
        - interfaces/
            - actions/
                - management/
                    - commands/
            - dashboard/
                - orders/
                - products/
                - users/
            - store/
                - account/
                - basket/
                - checkout/
                - products/
    - tests/
        - functional/
        - unit/
