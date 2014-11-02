You can use the **Domain specific language**.  
It is available by using the **DSL** and **DSLInterface**.

```php
use \expectation\DSL;
use \expectation\DSLInterface;

class TestCase implements DSLInterface
{

    use DSL;

    public function test()
    {
        $this->expect(true)->toBeTrue();
    }

}
```