At this point you have all the code you need to create random Person instances, you just need a place to put it.  The easiest place for the sake of this example is probably just BootStrap.groovy.

```groovy
def init = { servletContext ->
		//////////////// LOAD RANDOM DATA FROM FILES /////////////////
		def ssns = this.class.classLoader.getResourceAsStream("data/ssns.txt").text.split('\n')
		def firstNames = this.class.classLoader.getResourceAsStream("data/first_names.txt").text.split('\n')
		def lastNames = this.class.classLoader.getResourceAsStream("data/last_names.txt").text.split('\n')

		def addressStrings = this.class.classLoader.getResourceAsStream("data/addresses.txt").text.split('\n\n')

		def addresses = addressStrings.collect {
			def lines = it.split('\n')

			Address address = new Address()
			address.line1 = lines[0]
			if(lines.size() > 3) address.line2 = lines[1]

			def lastLine = lines.last().split()
			// everything up to the last two elts in the array is the state
			// use a range to strip the trailing comma
			address.city = lastLine[0 .. lastLine.size() -3].join(' ')[0..-2]
			address.state = lastLine[-2]
			address.zip = lastLine.last()

			return address
		}

		//////////////// POPULATE AND SAVE RANDOM PERSON OBJECTS ////////////////
		def random = { lst -> lst[new Random().nextInt(lst.size())] }
		def people = (1..50000).collect {
			def ssn = random(ssns)
			ssns -= ssn // single-use ssns
			new Person(
					firstName: random (firstNames),
					lastName: random (lastNames),
					address: random(addresses),
					ssn: ssn,
					)
		}
		people*.save(failOnError:true)

	}

```

So what do you need for a UI?

```
grails create-scaffold-controller Address
grails create-scaffold-controller Person
```

Then in the controller classes
```groovy
class AddressController {
	static scaffold = true
}

class PersonController {
	static scaffold = true
}
```

This will dynamically scaffold the views at runtime (so there's no gsps file to update/edit). You could alternatively use GGTS (or whatever) to create the controllers and views.