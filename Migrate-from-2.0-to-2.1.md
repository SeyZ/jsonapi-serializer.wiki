# Migrate from 2.0 to 2.1

If you suddenly have this error:  `JSONAPISerializer is not a function`, you're probably in the right place. Don't worry, the migration is simple.


 **Before**

    var JSONAPISerializer = require('jsonapi-serializer');
    new JSONAPISerializer(type, data, opts);

**Now**

    var JSONAPISerializer = require('jsonapi-serializer').Serializer;
    new JSONAPISerializer(type, opts).serialize(data);