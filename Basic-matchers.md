### Equal matching

    expectation\expect('foo')->toEqual('foo'); //pass
    expectation\expect(1)->toEqual(1); //pass
    expectation\expect(new stdClass())->toEqual(new stdClass()); //fail

    expectation\expect(true)->toBeTrue();   //pass
    expectation\expect(false)->toBeFalse();   //pass
    expectation\expect(null)->toBeNull();   //pass

### Type matching

    expectation\expect('foo')->toBeA('string');
    expectation\expect('foo')->toBeAn('string');
    expectation\expect('true')->toBeString();
    expectation\expect(1)->toBeInteger();
    expectation\expect(1.1)->toBeFloat();
    expectation\expect(1.1)->toBeDouble();
    expectation\expect(true)->toBeBoolean();

### Exception matching

    expectation\expect(function() {
	    throw new RuntimeException();
    })->toThrow('RuntimeException');

### Length matching

    expectation\expect([1])->toHaveLength(1);
    expectation\expect("a")->toHaveLength(1);
    expectation\expect(new ArrayObject([1]))->toHaveLength(1);

### Print matching

    expectation\expect(function() {
	    echo 'foo';
    })->toPrint('foo'); //pass

### Inclusion matching

	expectation\expect("barfoo")->toContain("foo");
	expectation\expect("foo")->toContain(["foo", "fo"]);
	expectation\expect(["bar", "foo"])->toContain("foo");
	expectation\expect(["bar", "foo"])->toContain(["bar", "foo"]);
	expectation\expect(["bar", "foo"])->toContain("bar", "foo");
	expectation\expect(["foo" => "bar"])->toHaveKey("foo");

### Numeric matching

	expectation\expect(4)->toBeGreaterThan(3);
	expectation\expect(2)->toBeLessThan(3);
	expectation\expect(2)->toBeWithin(1, 3);
