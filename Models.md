## Models

### Artist
Attributes:
* name (string)
* image (string) - url

Relationships:
* albums (hasMany)
* songs (hasMany)

### Album
Attributes:
* title (string)
* releaseDate (string) - 'MM/DD/YYYY'

Relationships:
* artist (belongsTo)
* songs (hasMany)

### Song
Attributes:
* title (string)
* length (integer) - time in seconds

Relationships:
* artist (belongsTo)
* album (belongsTo)