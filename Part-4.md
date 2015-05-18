# Generate random instances in a unit test

First, we need to decide which unit test to use.  You could have created a new unit test using ``grails create-unit-test`` or even ``grails create-integration-test``.  If you used GGTS or ``grails`` on the command line to create your domain objects, then you'll probably have a ``PersonSpec`` or ``PersonIntegrationSpec`` already in your project.  

Having settled upon a unit test to put all this junk, we might wind up with something like

```groovy
void "test something"() {
	setup:
	def random = { lst -> lst[new Random().nextInt(lst.size())] }

	when:
	def people = (1..50000).collect {
		def ssn = random(ssns)
		new Person(
			firstName: random (firstNames),
			lastName: random (lastNames),
			address: random(addresses),
			ssn: ssn,
		)
	}
	people*.save(failOnError:true)

	then:
	false //until we have a better assertion
}

```


The next piece is to verify uniqueness.  If you attempted to do this in a brute force manner, you probably ran into problems. [It's taking forever to do this verify unique thing!](#its-taking-forever-to-do-this-verify-unique-thing)

# Gotchas

## save() isn't saving in my unit test!
It's probably a validation thing.  Consider this example:

```
class Address {
   String line1,line2,city,state,zip
}

new Address(
  line1:'123 Main St', 
  city:'Omaha', 
  state:'NE', 
  zip:'68136'
).save()

assert Address.findByCity('Omaha').size() > 0 // fails
```
Why does this not work?  By default, all fields are non-nullable, so ``line2`` fails validation.  Your options to catch this are check the return value of ``save()``, e.g. ``if(!address.save()) //do stuff`` or tell GORM to throw an exception if validation fails ``address.save(failOnError:true)``.  If ``grails.gorm.failOnError=true`` is set in Config.groovy, then it will occur automatically.  See the docs for [save](https://grails.github.io/grails-doc/latest/ref/Domain%20Classes/save.html).

This will give you some clues as to why your save() isn't working.


## Not-null property references a transient value
It may be the case that you ran into something like this:

> org.springframework.dao.InvalidDataAccessApiUsageException: Not-null property references a transient value - transient instance must be saved before current operation : moo.qats.model.Person.address -> moo.qats.model.Address; nested exception is org.hibernate.TransientPropertyValueException: Not-null property references a transient value - transient instance must be saved before current operation : moo.qats.model.Person.address -> moo.qats.model.Address


Check out [GORM Gotchas Part 2](http://spring.io/blog/2010/07/02/gorm-gotchas-part-2/) for an explanation.  If you got this exception, then in all likelihood you have code that resembles this:

```groovy
def addresses = [ new Address(...), new Address(...)]

//the above addresses are transient!

Person person = new Person(
  firstName: random (firstNames),
  lastName: random (lastNames),
  ssn: random(ssns),
  address: random(addresses)
).save(failOnError:true)
```

It would be nice if GORM would cascade this for you, and it will if you use [belongsTo](http://grails.github.io/grails-doc/latest/ref/Domain%20Classes/belongsTo.html).  Or you could just call .save() on the addresses here.

The question I would ask you, then, is what is the difference between the two?  

## It's taking forever to do this verify unique thing!

What's the [Big-O](http://en.wikipedia.org/wiki/Big_O_notation) hit you take when you have to check uniqueness?  (Hint: the naive algorithm is O(n^2)).  Can you think of a faster way?  What if we just enforce unique ssns?

As for a method in the unit test, you could probably reduce it down to something like this:

```groovy
boolean assertUnique(people){
   // fail if this doesn't work, otherwise
   assert people*.ssn.unique().size() == people.size()
   true //if we make it this far, our assertion was ok
}
```

then your unit test method would be

```groovy
void "test something"() {
		setup:
// init...		

		when:
		def people = (1..50000).collect { ... }
// other stuff...
		then:
		assertUnique (people)
		
	}

```