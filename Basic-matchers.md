### Equal matching

    expectation\('foo')->toEqual('foo'); //pass
    expectation\(1)->toEqual(1); //pass
    expectation\(new stdClass())->toEqual(new stdClass()); //fail

    expectation\(true)->toBeTrue();   //pass
    expectation\(false)->toBeFalse();   //pass
    expectation\(null)->toBeNull();   //pass

### Type matching

    expectation\('foo')->toBeA('string');
    expectation\('foo')->toBeAn('string');
    expectation\('true')->toBeString();
    expectation\(1)->toBeInteger();
    expectation\(1.1)->toBeFloat();
    expectation\(1.1)->toBeDouble();
    expectation\(true)->toBeBoolean();

### Exception matching

    expectation\(function() {
	    throw new RuntimeException();
    })->toThrow('RuntimeException');

### Length matching

    expectation\([1])->toHaveLength(1);
    expectation\("a")->toHaveLength(1);
    expectation\(new ArrayObject([1]))->toHaveLength(1);

### Print matching

    expectation\(function() {
	    echo 'foo';
    })->toPrint('foo'); //pass

### Inclusion matching

	expectation\("barfoo")->toContain("foo");
	expectation\("foo")->toContain(["foo", "fo"]);
	expectation\(["bar", "foo"])->toContain("foo");
	expectation\(["bar", "foo"])->toContain(["bar", "foo"]);
	expectation\(["bar", "foo"])->toContain("bar", "foo");
	expectation\(["foo" => "bar"])->toHaveKey("foo");

### Numeric matching

	expectation\(4)->toBeGreaterThan(3);
	expectation\(2)->toBeLessThan(3);
	expectation\(2)->toBeWithin(1, 3);