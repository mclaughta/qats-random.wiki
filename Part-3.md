There are a multitude of ways to populate the Address object, and no shortage of places to do so. In script form, you might do something like this:

```groovy
import moo.qats.model.*
import grails.converters.JSON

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
```

