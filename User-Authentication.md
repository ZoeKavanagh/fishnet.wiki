# User Authentication

## Notes from Authentication

```
before_action :authenticate_user!
```
should come after protect_from_forgery in the controller before_action helper
