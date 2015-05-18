What did you learn about putting files on the classpath?  Where did you wind up having to put them?

Moving ahead a bit, you may have determined that your code might need to look like this
```groovy
// load text files, store them into Lists
def ssns = this.class.classLoader.getResourceAsStream("data/ssns.txt").text.split('\n')
def lastNames = this.class.classLoader.getResourceAsStream("data/last_names.txt").text.split('\n')
```
There are MANY other solutions, this is just an example, and a fairly Groovy one.  Note that groovy has saved us having to put in boilerplate ``try { } catch (IOException e) {}``, a bunch of temporary objects (some sort of InputStream, some sort of Reader, maybe some String tokenization code, etc).

To answer the question, the code needs to wind up in the classes directory in the war file that Grails builds.  Placing the files in any of the following places would (probably?) work

* src/groovy
* src/java

(for the record, grails-app/conf was what I probably would have decided upon)

And a whole host of other places (jar files, even)

If you were to just implement this in a script, you'd wind up with something like this
```groovy
def dataDir = new File(getClass().protectionDomain.codeSource.location.path).parentFile.parent  + "/grails-app/conf/data/"

def lastNames = new File("${dataDir}/last_names.txt").text.split('\n')
def ssns = new File("${dataDir}/ssns.txt").text.split('\n')

def random = { lst -> lst[new Random().nextInt(lst.size())] }

class Person { String ssn, lastName } 

(1..100) .collect {
	Person p = new Person(ssn: random(ssns), lastName: random(lastNames))
}.each {
	println "${it.ssn}: ${it.lastName}"
}
```