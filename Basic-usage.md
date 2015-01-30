There is a need to set up to be able to use it.

```php
\expectation\Expectation::configure();
```

Use example is as follows.

```php
expectation\expect(1)->toEqual(1);
expectation\expect(true)->toBeTruthy();
expectation\expect(true)->toBeFalsy();
```
