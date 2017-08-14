For smaller or simpler projects it is convenient to move the config array data directly into the `UserPolicy` Class.

```php
<?php

namespace App\Policies;

use UnstoppableCarl\Arbiter\Policies\UserPolicy as ArbiterUserPolicy;

class UserPolicy extends ArbiterUserPolicy
{
    public static function primaryRoleAbilities()
    {
        return [];
    }

    public static function targetSelfOverrides()
    {
        return [];
    }
}
```

```php
<?php
namespace App\Providers;

use UnstoppableCarl\Arbiter\Policies\UserPolicy;
use UnstoppableCarl\Arbiter\Providers\Concerns\HandlesArbiterBindings;

class ArbiterServiceProvider
{
    use HandlesArbiterBindings;

    public function register()
    {
        $this->registerUserAuthority();
        $this->registerTargetSelfOverrides();
    }

    protected function userAuthorityPrimaryRoleAbilities()
    {
        return UserPolicy::primaryRoleAbilities();
    }

    protected function targetSelfOverrides()
    {
        return UserPolicy::targetSelfOverrides();
    }
}

```