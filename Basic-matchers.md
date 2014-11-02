### Equal matching

    expect('foo')->toEqual('foo'); //pass
    expect(1)->toEqual(1); //pass
    expect(new stdClass())->toEqual(new stdClass()); //fail

    expect(true)->toBeTrue();   //pass
    expect(false)->toBeFalse();   //pass
    expect(null)->toBeNull();   //pass

### Type matching

    expect('foo')->toBeA('string');
    expect('foo')->toBeAn('string');
    expect('true')->toBeString();
    expect(1)->toBeInteger();
    expect(1.1)->toBeFloat();
    expect(1.1)->toBeDouble();
    expect(true)->toBeBoolean();

### Exception matching

    expect(function() {
	    throw new RuntimeException();
    })->toThrow('RuntimeException');

### Length matching

    expect([1])->toHaveLength(1);
    expect("a")->toHaveLength(1);
    expect(new ArrayObject([1]))->toHaveLength(1);

### Print matching

    expect(function() {
	    echo 'foo';
    })->toPrint('foo'); //pass

### Inclusion matching

	expect("barfoo")->toContain("foo");
	expect("foo")->toContain(["foo", "fo"]);
	expect(["bar", "foo"])->toContain("foo");
	expect(["bar", "foo"])->toContain(["bar", "foo"]);
	expect(["bar", "foo"])->toContain("bar", "foo");
	expect(["foo" => "bar"])->toHaveKey("foo");

### Numeric matching

	expect(4)->toBeGreaterThan(3);
	expect(2)->toBeLessThan(3);
	expect(2)->toBeWithin(1, 3);