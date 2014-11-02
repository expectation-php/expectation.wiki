Create custom matchers
--------------------------------

Please inherited the **AbstractMatcher** If you want to create a matcher.
And please implement the method **match**, **getFailureMessage**, of **getNegatedFailureMessage**.

Please use the **Lookup annotations** always in the match method.


```php
use expectation\AbstractMatcher;
use expectation\matcher\annotation\Lookup;

class StrictEqualMatcher extends AbstractMatcher
{

	/**
	 * @Lookup(name="toEql")
	 * @param mixed $actual
	 */
	 public function match($actual)
	 {
	     $this->actualValue = $actual;
	     return $this->expectValue === $this->actualValue;
	 }

	 /**
	  * @return string
	  */
	 public function getFailureMessage()
	 {
	     $actual = $this->formatter->toString($this->actualValue);
	     $expected = $this->formatter->toString($this->expectValue);
	     return "Expected {$actual} to be {$expected}";
	 }

	 /**
	  * @return string
	  */
	 public function getNegatedFailureMessage()
	 {
	     $actual = $this->formatter->toString($this->actualValue);
	     $expected = $this->formatter->toString($this->expectValue);
	     return "Expected {$actual} not to be {$expected}";
	 }
}
```


Change the configuration file
--------------------------------

I'll add the load setting in the configuration file. 
Do load the class directly, you can choose either to load from the namespace.

### Load from namespace

```php
<?php

return [
    'classes' => [],
    'namespaces' => [
        '\package\matcher' => __DIR__ . '/matcher/'
    ]
];
```

### Load from class file

```php
<?php

return [
    'classes' => [
        '\package\matcher\StrictEqualMatcher'
    ],
    'namespaces' => []
];
```

Try to use the matcher
--------------------------------

You load the configuration file to try.

```php
Expectation::configureWithFile('expectation.config.php');
```

It is possible to make use of matcher as follows now.  
**toEql** is the method name that you specified in the annotation.

```php
expect(true)->toEql(true);
```
