### Install
```
composer init
```

```
composer require startie/framework
```

### composer.json
```
"autoload": {
    "classmap": [
        "backend/Components",
        "backend/Controllers",
        "backend/Models",
        "backend/Providers"
    ]
},
```

### index.php
```
<?php

require 'backend/Config/Bootstrap/Common.php';
```