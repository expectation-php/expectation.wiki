Requirements
---------------------------
* PHP >= 5.4


Installation
---------------------------

Please add the following items to **composer.json**.  
Then please run the **composer install**.

    {
        "require-dev": {
            "expectation/expectation": "1.3.1"
        }
    }

Basic usage
---------------------------

There is a need to set up to be able to use it.

	\expectation\Expectation::configure();

Use example is as follows.

	expect(1)->toEqual(1);
	expect(true)->toBeTrue();
	expect(true)->toBeFalse();
