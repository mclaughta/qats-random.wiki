# Generate random instances in a unit test

First, we need to decide which unit test to use.  You could have created a new unit test using ``grails create-unit-test`` or even ``grails create-integration-test``.  If you used GGTS or ``grails`` on the command line to create your domain objects, then you'll probably have a ``PersonSpec`` or ``PersonIntegrationSpec`` already in your project.  

# Gotchas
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